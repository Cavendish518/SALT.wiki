In the following, we will used LMB for the left mouse button, MMB for middle mouse button, and RMB for the right mouse button. Usually it is meant that you click with with the respective button to activate the functionality.
### Overview

![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/point_labeler_gui.png)
The point cloud is shown in the main view (1), where you also navigate with the mouse to get a closer view of the point cloud.
The labels are selected in the box (2), where the currently selected label is shown by a pressed button. You can also select a label for filtering by using `CTRL` and clicking on the button. The timeline (3) enables you to select a specific laser scan, but this is only visible if you select show single scan from the Visuals tab of (2). The tile selector (4) is used to select a tile from a larger point cloud. The buttons in (5) are used for opening, saving a tile, reverting, etc.

### Navigation in the Point Cloud

There are three colored vectors which in the **tile**-coordinate system
correspond to:
* red vector for the x-direction
* green vector for the y-direction
* blue vector for the z-direction

In the console output you will see the **tile**-coordinates of the currently selected tile.
For example, `200, -100, 50` denotes the tile at
`x = 200 (red direction), y = -100 (green direction)` with `tile size = 50`.
![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/tile_coordinate_system_labeled.png)

#### Tile selection

As the whole point cloud contains billions of points, we use a *tile* to represent a small part of the point cloud. In the tile selection view on the left side, you can select square to load all point inside the selected tile. The currently selected tile is highlighted by a orange border.

The red line running through the tiles shows the path of the
car driving through the scene.

<p align="center">
  <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/tiles_window_coordinate_system_labeled.png" height="50%",width="60%">
</p>

#### Moving the camera 

You have to hold the <kbd>Ctrl</kbd>-button for moving around in the scene.
Moving is still possible even while having the brush or polygon tool selected.

##### Default

The following actions will change the viewpoint of the camera:

| | |
|-|-|
| ![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/LMB_HV_ctrl.png) | Move in the x-y-direction _relative to the camera angle_ (stay in z=constant plane) |
|  ![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/MMB_HV_ctrl.png)  | Move in the y-z-direction _relative to the camera angle_ (stay in x=constant plane) |
| ![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/RMB_HV_ctrl.png ) | Change viewing angle of the camera |
| ![](https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/Scroll_ctrl.png )  | Zoom in/out

### Dataset
The point labeling tool expects the data in a certain folder format.

#### Preparing the dataset

The data must be organized as follows:

<pre>
sequence folder
├── velodyne/             -- directory containing ".bin" files with Velodyne point clouds.   
├── labels/   [optional]  -- label directory, will be generated if not present.  
├── image_2/  [optional]  -- directory containing ".png" files from the color camera.
├── image_3/  [optional]  -- directory containing ".png" files from the other color camera (there are stereo cameras mounted on the car).
├── calib.txt             -- calibration of velodyne vs. camera. needed for projection of point cloud into camera.  
└── poses.txt             -- file containing the poses of every scan, see below on how to obtain them.
</pre>

The velodyne folder contains the Velodyne scans in the KITTI `.bin` format, i.e., just binary floats, where each point is represented by 4 consecutive floats `(x,y,z,remission)`. The `calib.txt` contains the transformation from the Velodnye to the cameras, which is needed to convert the poses in `poses.txt`. We kept the original convention that the ground truth poses are given in the camera coordinate system. Thus each pose is transformed via `T.inv() * pose * T` into the velodyne coordinate system, where `T` corresponds to the transformation from Velodyne to camera coordinate system. The `poses.txt` contains the pose for each scan, which is applied before visualizing the points.

### Keyboard-Shortcuts
|Key|Function|
|:-:|-|
| <kbd>+</kbd><kbd>-</kbd>  | Change point size |
|<kbd>F1</kbd><kbd>F2</kbd><kbd>F3</kbd>| Change brush radius to 10/25/50 | 
| <kbd>1</kbd> | brush|
| <kbd>2</kbd> | polygon|
| <kbd>O</kbd> | overwrite|
| <kbd>F</kbd> | filter|
| <kbd>W</kbd><br><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> | Move camera parallel to the ground |
| <kbd>C</kbd> | Change view to camera image perspective |
|<kbd>&leftarrow;</kbd><kbd>&rightarrow;</kbd>| Next/Previous camera image |
| <kbd>R</kbd> | Activate ground removal |
| <kbd>Q/E</kbd> | Increase/Decrease threshold for ground removal. |
| <kbd>space</kbd> | Select instance. |
| <kbd>J</kbd> or <kbd>0</kbd> | Join instances. |

### Labeling

There are some tools and features that should make it possible to easily label even complicated point clouds.

<img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/labeling.png" width="500">


#### Labels

The currently active label that will be used to label points is selected from the colored label buttons in the toolbox.

#### Tools

The **brush tool** <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/brush.png" width=20 height=20> is used to "paint" the selected label onto an area around the current mouse cursor position by pressing the LMB. The size of the area that will be labeled can be selected by using the slider below the tool buttons or by selecting a specific size from the numbered buttons above.

The **polygon tool** <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/polygon.png" width=20 height=20> labels all points inside a given polygon. The polygon is defined by selecting corner points with the LMB. The polygon is completed by pressing the RMB.

#### Overwrite Labels

If the overwrite mode is active <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/overwrite_on.png" width=20 height=20>, i.e., the button is pressed/down, the aforementioned labeling tools will just overwrite or replace all labels inside the tool area.  If the overwrite mode is deactivated <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/overwrite_off.png" width=20 height=20> the labeling tool will only replace unlabeled points, i.e., already labeled points will not be relabeled.

#### Filter Labels

As a general strategy, the annotator should label easily accessible objects in the beginning,
then all the points belonging to a certain class can be hidden from view so that
previously occluded points can be accessed.

After you activate the `Filter Labels` button <img src="https://github.com/Low-Keyy/SALT_WIKI_IMG/blob/main/wiki/filter.png" width=20 height=20> you can <kbd>Ctrl</kbd> + LMB on a label to hide/show it in the window.
A dashed blue line around a label button indicates that the filtering is active and the class is hidden from the view.

### Setting
In the `settings.cfg` files,
which should be located in `point_labeler/bin`,
you can change the followings options:

<pre>
tile size: 100.0   # size of a tile (the smaller the fewer scans get loaded.)
max scans: 500    # number of scans to load for a tile.
min range: 0.0    # minimum distance of points to consider.
max range: 50.0   # maximum distance of points in the point cloud.
add car points: true # add points at the origin. Default: false.
</pre>

The `tile size` influences directly the number of points loaded and therefore sometimes it makes sense to increase this value.
### Showing-Scans
#### Show single scan

If you select the `show single scan` check-box only the points belonging to a single Lidar-Pulse
will be shown.
Use the slider at the bottom or 
the two buttons <kbd><</kbd> and <kbd>></kbd> next to the slider
to move backwards or forwards through the single scans.

The button `showImage` opens a new window and displays one of the RGB-images
belonging to the scan that is currently selected,
you can also use the slider at the bottom to flip through those.

#### Show all points

Activating this checkbox allows you to display a small range of points
overlapping with the neighbouring tiles.