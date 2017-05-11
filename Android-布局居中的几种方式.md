Android的布局文件中，如果想让一个组件（布局或View）居中显示在另一个布局（组件）中，可以由这么几种做法：

- android:layout_gravity
- android:gravity
- android:layout_centerInParent

layout_gravity

android:layout_gravity，用来指定当前组件（布局或View）在父组件（布局）中的位置，父布局应该是LinearLayout或者它的后裔。
取值:
- center_vertical
- center_horizontal
- center
