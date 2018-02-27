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

