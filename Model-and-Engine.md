## Story Map
[[https://github.com/grantbarry29/The-Last-Group/blob/main/story_map.png|alt=story_map]]

## Engine Architecture
[[https://github.com/grantbarry29/The-Last-Group/blob/main/engine_architecture2.png|alt=engine_architecture]]
<br>
### Vehicle info handler
<p>Vehicle info handler makes calls given the vehicle id returned from convolutional neural network. The vehicle info handler will make calls to the Ebay API in order to retrieve vehicle price vehicle ID and to the Vehicle Specification DB to retrieve vehicle specs given a vehicle id. It will return this info back to the front end. </p>

### Vehicle Specification DB
<p>Vehicle Specification DB will be an internally implemented DB based off of downloaded vehicle data (readily available online for free). Calls to this DB will return vehicle information (Model) based on vehicle name.  </p>

### Vehicle Pricing DB
<p>The Pricing DB is another internally implemented DB based off of downloaded vehicle data that returns a range of potential prices for vehicles given a specific make, model, and year range of the vehicle. The returned range can be quite large given the varying prices of used vehicles. </p>

### Stanford Vehicle Identification
<p>Tensorflow convolutional neural networks will be used for two purposes. First, a neural network will be used with google image datasets to help find the shape of a vehicle within a given picture. Second, another neural network will be used with specific vehicle names, years, and descriptions in order to predict what model of vehicle is within a given picture. </p>
