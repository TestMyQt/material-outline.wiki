## Week 4 - C++ and QML (20h)

### [4.00 Context Properties](https://github.com/TestMyQt/material-outline/wiki/4.00) (P0 | 1h)

_Objective: How to communicate between C++ and QML_

### [4.01 Context Objects](https://github.com/TestMyQt/material-outline/wiki/4.01) (P0 | 1h)

### [4.02 Calling QML from C++ and vice versa](https://github.com/TestMyQt/material-outline/wiki/4.02) (P0 | 3h)

### [4.03 Registration](https://github.com/TestMyQt/material-outline/wiki/4.03) (P0 | 1h)

### [4.04 QML Plugins](https://github.com/TestMyQt/material-outline/wiki/4.04) (P0 | 2h)

_Objective: Right way of doing registratoin_

### [4.05 Custom QObjects](https://github.com/TestMyQt/material-outline/wiki/4.05) (P0 | 3h)

_Objective: Deriving good types for QML_

* http://wiki.qt.io/How_to_Use_a_Custom_Class_in_C%2B%2B_Model_and_QML_View

### [4.06 Hierarchical Models](https://github.com/TestMyQt/material-outline/wiki/4.06) (P1 | 3h)

_Objective: Tree model_

* Pages: 201

### [4.07 ListView vs TreeView](https://github.com/TestMyQt/material-outline/wiki/4.07) (P0 | 2h)

_Objective: List vs Tree_

* Pages: 204-217

### [4.08 Custom Painted Items](https://github.com/TestMyQt/material-outline/wiki/4.08) (P1 | 3h)

### [4.09 Shapes](https://github.com/TestMyQt/material-outline/wiki/4.09) (?? | ??)

### [4.10 Scene Graph Item](https://github.com/TestMyQt/material-outline/wiki/4.10) (P1 | 3h)

### [4.11 QPainter](https://github.com/TestMyQt/material-outline/wiki/4.11) (P1 | 3h)

* http://wiki.qt.io/How_to_use_QPainter

### Exercise for Week 4 - Gallery Application

Implement a gallery application, which allows user to manage images, which are read from any URL. The application should contain several views: one view to show image thumbnails, one to show an image in the larger size, and a view to capture images with a camera. 

* Use Qt Quick Controls 2, whenever possible.
* Implement a read/write model to store image details. The model must be derived from QAbstractTableModel. It should have at least two columns: an image url and an image name. The model object should be a singleton. 
* The main view should show the images from the model. Use PathView to show image thumbnails and image names. The user must be able to remove images by pressing a 'D' key or clicking on a delete button in the view delegate.
* If the image is clicked on or touched, show another view with a larger version of the thumbnail. Implement a magnifying glass to this view. It can be a simple mouse click, which scales the image up or down. Implement functionality to navigate back to the previous view as well. 
* There should be three ways to add new images to the model. A file dialog, a query dialog or a camera. Implement the camera capture to its own view. The query dialog simply asks the user for the image URL and name. 
* Notify the user in a message dialog about (un)successful user interactions: image added to the model, image addition failed, camera not available etc. 