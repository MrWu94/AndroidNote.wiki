基于Android 7.0源码分析，分析activity启动流程

涉及到的类

```java
frameworks/base/services/core/java/com/android/server/am/
  - ActivityManagerService.java
  - ActivityStarter.java
  - ActivityStackSupervisor.java
  - ActivityStack.java
  - ActivityRecord.java
  - ProcessRecord.java

frameworks/base/core/java/android/app/
  - IActivityManager.java
  - ActivityManagerNative.java (内含AMP)
  - ActivityManager.java
  
  - IApplicationThread.java
  - ApplicationThreadNative.java (内含ATP)
  - ActivityThread.java (内含ApplicationThread)
  
  - ContextImpl.java
```

1、启动流程调用链
```java
Activity.startActivity
Activity.startActivityForResult
Instrumentation.execStartActivity
AMP.startActivity
AMN.onTransact
AMS.startActivity
ActivityStarter.startActivityMayWait
ActivityStarter.startActivityLocked
ActivityStarter.startActivityUnchecked
ActivityStackSupervisor.resumeFocusedStackTopActivityLocked
ActivityStack.resumeTopActivityUncheckedLocked
ActivityStack.resumeTopActivityInnerLocked
```
ActivityStarter是新添加的类，Google的注释明确了这个类的作用是解析Intent和flag（启动模式等参数），来决定如何启动Activity和调整任务栈。

```java
if (mResumedActivity != null) {
            pausing |= startPausingLocked(userLeaving, false, next, dontWaitForPause);
        }
```

Pause正在显示的Activity

```java
ActivityStack.startPausingLocked 
ApplicationThread.schedulePauseActivity
ActivityThread.H.handleMessage(PAUSE_ACTIVITY)
ActivityThread.handlePauseActivity
ActivityThread.performPauseActivity
//ActivityThread.callCallActivityOnSaveInstanceState//有需要时，SaveInstacneState会在这里调用
ActivityThread.performPauseActivityIfNeeded
Instrumentation.callActivityOnPause
Activity.performPause
Activity.onPause
```

ActivityStack.startPausingLocked通过mResumedActivity的IApplicationThread Binder来让流程进入当前应用的ActivityThread处理Pause操作。

```java
final boolean startPausingLocked(boolean userLeaving, boolean uiSleeping,
            ActivityRecord resuming, boolean dontWait) {
    ...
    ActivityRecord prev = mResumedActivity;
    if (prev.app != null && prev.app.thread != null) {
            try {
                mService.updateUsageStats(prev, false);
                //
prev.app.thread分别是ActivityRecord，ProcessRecord和IApplicationThread
                prev.app.thread.schedulePauseActivity(prev.appToken, prev.finishing,
                        userLeaving, prev.configChangeFlags, dontWait);
            } ...
    }
    ...
}
```

ApplicationThread中的方法都会通过消息转发给ActivityThread的Handler做处理。 
更多关于ActivityThread的信息会在后面启动进程的时候提到。

关于onStop的执行
只要Activity完成onPause，之后下一个Activity就可以启动了，因此Activity onStop的执行放到ActivityThread的IdleHandler中，当ActivityThread的MessageQueue处理完队列中的消息后，再去执行Activity.onStop，提高应用启动的效率。

提示：完成onPause是启动下一个Activity的必要条件，因此onPause中最好不要执行耗时的操作。

调用栈如下：

```java
MessageQueue.next//完成队列中所有消息处理后
ActivityThread.Idler.queueIdle
ActivityManagerNative.activityIdle
ActivityManagerService.activityIdle
ActivityStackSupervisor.activityIdleInternalLocked
ActivityStack.stopActivityLocked
ApplicationThread.scheduleStopActivity
ActivityThread.H.sendMessage(STOP_ACTIVITY)
ActivityThread.H.handleMessage
ActivityThread.handleStopActivity
ActivityThread.performStopActivityInner
//ActivityThread.callCallActivityOnSaveInstanceState
Activity.performStop
Activity.onStop
```

ActivityThread中IdleHandler的定义：

```java
//ActivityThread.java
private class Idler implements MessageQueue.IdleHandler {
        @Override
        public final boolean queueIdle() {
            ActivityClientRecord a = mNewActivities;
            ...
            if (a != null) {
                mNewActivities = null;
                IActivityManager am = ActivityManagerNative.getDefault();
                ActivityClientRecord prev;
                do {
                    if (a.activity != null && !a.activity.mFinished) {
                        try {
                            //MessageQueue目前灭有待处理消息，告知ams执行idle处理
                            am.activityIdle(a.token, a.createdConfig, stopProfiling);
                            a.createdConfig = null;
                        } catch (RemoteException ex) {
                            throw ex.rethrowFromSystemServer();
                        }
                    }
                    prev = a;
                    a = a.nextIdle;
                    prev.nextIdle = null;
                } while (a != null);
            }
            return false;
        }
    }
```
完成onPause是启动下一个Activity的必要条件，因此onPause中最好不要执行耗时的操作。

## Activity Paused执行完成后
//activity pause完成
```java
ActivityThread.handlePauseActivity
ActivityManagerNative.getDefault().activityPaused
ActivityManagerService.activityPaused
ActivityStack.activityPausedLocked
ActivityStack.completePauseLocked
ActivityStackSupervisor.resumeFocusedStackTopActivityLocked
ActivityStack.resumeTopActivityUncheckedLocked
ActivityStack.resumeTopActivityInnerLocked
ActivityStackSupervisor.startSpecificActivityLocked
```

