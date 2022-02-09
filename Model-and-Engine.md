## Story Map
[[https://github.com/grantbarry29/The-Last-Group/blob/main/story_map.png|alt=story_map]]

## Engine Architecture
[[https://github.com/grantbarry29/The-Last-Group/blob/main/engine_architecture.png|alt=engine_architecture]]
<br>
### Vehicle info handler
<p>Vehicle info handler makes calls given the vehicle id returned from convolutional neural network. The vehicle info handler will make calls to the Ebay API in order to retrieve vehicle price vehicle ID and to the Vehicle Specification DB to retrieve vehicle specs given a vehicle id. It will return this info back to the front end. </p>

### CarsXE API (eBay API)
<p>CarsXE API (and eBay API) will be used primarily for vehicle pricing (whether used or new). Our engine will make calls to the CarsXE API (and eBay API) given the name of a vehicle in order to find estimations on price of a similar vehicle. Estimations may be broad due to mileage variance in used cars. </p>

### Vehicle Specification DB
<p>Vehicle Specification DB will either be an internally implemented DB based off of download vehicle data (readily available online for free) or an online API providing vehicle specifications. Calls to this DB will return vehicle information (horsepower, torque, weight, etc) based on vehicle name. </p>

### Convolutional Neural Network
<p>Tensorflow convolutional neural networks will be used for two purposes. First, a neural network will be used with google image datasets to help find the shape of a vehicle within a given picture. Second, another neural network will be used with specific vehicle names, years, and descriptions in order to predict what model of vehicle is within a given picture. </p>
