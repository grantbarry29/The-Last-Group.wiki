# Car-Recognition
We will using the open source code that was part of a Stanford research project at https://github.com/foamliu/Car-Recognition for our backend image processing. Using this algorithm we will be making our own api to do the exact task that we need.

The Car-Recognition algorithm quickly classifies an image into one of 196 possible make and models. We need to use this algorithm and attach a few other data points in order to form our api. The 3 main reason we will be using it are to:
* Use image recognition to find list of possible cars and their brands, models, and years
* Return an image attached to each likely car
* Find average market value of each prediction


## Image Recognition
Input: image of car  
Output: arrays containing the classification of a car with probability, an image associated with the classification, and a price estimate.

Example search:

`POST "https://18.218.44.128/postcars"  HTTP/1.1`  
`Host: https://18.218.44.128/`  
`Content-Type: application/json`  
`Body: SOME_IMAGE_URI`  

Example return:

```
{
    "text": [
        "Dodge Caravan Minivan 1997,  prob: 0.9999954700469971",
        "Ford Mustang Convertible 2007,  prob: 3.4146469261031598e-06",
        "GMC Acadia SUV 2012,  prob: 6.542855430780037e-07",
        "Dodge Ram Pickup 3500 Quad Cab 2009,  prob: 1.2928757087138365e-07"
    ],
    "image": [
        "https://18.218.44.128/media/0084.jpg",
        "https://18.218.44.128/media/0106.jpg",
        "https://18.218.44.128/media/0120.jpg",
        "https://18.218.44.128/media/0086.jpg"
    ],
    "prices": [
        "$533 - $926",
        "$3,676 - $7,305",
        "$9,991 - $19,990",
        "$11,930 - $19,928"
    ]
}
```  