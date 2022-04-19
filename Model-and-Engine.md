## Story Map
[[https://github.com/grantbarry29/The-Last-Group/blob/main/story_map.png|alt=story_map]]

## Engine Architecture
[[https://github.com/grantbarry29/The-Last-Group/blob/main/enginearch.png|alt=engine_architecture]]
<br>
### Vehicle Image handler
<p>The Vehicle Image handler maintains state on the frontend about the user's vehicle image and the returned vehicle image from the Stanford Vehicle Identification. It receives an image taken or selected from the user's phone and then sends the image via POST request to the Vehicle Identification. It then forwards the returned vehicle to main to retrieve our internal image of the vehicle. </p>


### Vehicle Image DB
<p>The training data already contains an image for each class of cars. The data was parse to make it more efficiently retrievable as part of the api. The vehicle id is used to index which image to return.</p>

### Vehicle Pricing DB
<p>The Pricing DB is another internally implemented DB based off of downloaded vehicle data that returns a range of potential prices for vehicles given a specific make, model, and year range of the vehicle. The returned range can be quite large given the varying prices of used vehicles. </p>

### Stanford Vehicle Identification
<p>The image recognition software was part of a <a href="https://github.com/foamliu/Car-Recognition">Stanford research experiment</a> into image recogniton. This uses 196 classes of cars and <a href="https://ai.stanford.edu/~jkrause/cars/car_dataset.html">16,185 test images</a> to train a convolutional neural network with the resnet152 architecture. Tensorflow and openCV are used for parallel computation.</p>
