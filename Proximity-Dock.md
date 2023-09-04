In this mode the joystick indicators are hidden and docking can be accomplished by dragging a pane close to the border of another pane.

While dragging a pane - when the mouse cursor reaches the area corresponding to the dock position a dock preview is shown. On mouse up the dragged pane is docked in the previewed location.

### Inner dock

In order to right dock a dragged pane 1 in pane 2, the cursor should be in the area defined by the right border of pane 2 and the right border offset to left. The offset distance is specified as a proximity dock threshold and is set to a value of `50px`.  In cases where there is a splitter, docking can be performed from both sides of the splitter.

![image](https://github.com/IgniteUI/igniteui-dockmanager/assets/49060557/70da8eef-f050-4dc8-93b3-1da409e28c79)

### Outer dock

To perform outer dock, you must first meet specific criteria. In Dock Manager, outer docking is only allowed within a document host, meaning you will be docking the target pane to the outer regions of the document host.

In order to perform an outer top dock for example, must fall within the region defined by the top border of the document host and stay within the top border offset. The offset distance is specified as a proximity dock outer threshold and is explicitly set to a value of `25px`. The  proximity dock threshold's value of `50px` remains unchanged which essentially means that in this scenario, only a `25px` area is available for inner docking. In cases where there is a splitter inside the document host, outer dock can be performed from both sides of the splitter.

![image](https://github.com/IgniteUI/igniteui-dockmanager/assets/19392175/36cedc1a-88a9-4bc5-8f14-77d330a622ce)

### Known Limitations

When proximity dock is enabled, users would not be able to perform an outer dock for both left and right and top and bottom positions from a single pane. For example in a scenario where two split panes are present with a splitter between them, users will be able to perform only an outer left dock when the dragged pane is over the left split pane and vice versa.

![image](https://github.com/IgniteUI/igniteui-dockmanager/assets/19392175/1d665638-94e6-4b47-87c9-765ae43bc6ba)

![image](https://github.com/IgniteUI/igniteui-dockmanager/assets/19392175/ab79a535-563c-4da5-870f-5fa939b1d9d0)
