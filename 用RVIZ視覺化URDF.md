```bash
$ cd $HOME/catkin_ws/src/my_robot_description/launch
$ vim rviz.launch
```

```xml
<?xml version="1.0"?>
<launch>

    <param name="robot_description" command="$(find xacro)/xacro --inorder '$(find my_robot_description)/urdf/robot.urdf'" />

    <!-- send fake joint values -->
    <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
        <param name="use_gui" value="False"/>
    </node>

    <!-- Combine joint values -->
    <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

    <!-- Show in Rviz  -->
    <node name="rviz" pkg="rviz" type="rviz" />

 </launch>
```

開啟RViz
` $ roslaunch my_robot_description rviz.launch`

在RViz中
點擊`add`，跳出視窗中下面Display Name搜尋`RobotModel`，點選OK

在左側欄中，Displays>Global Options>Fixed Frame 將原本的map 改為我們`robot.urdf`的`link name` 也就是`link_chassis`

error就會消失，同時BOX模型也會變成相對應的紅色

