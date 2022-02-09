# CarsXE API 
We will primarily be using CarsXE API to get our vehicle information. If it is not sufficient on its own, we may consult the eBay API.  

The CarsXE API helps lookup all kinds of information about vehicles, but the 3 main reason we will be using it are to:
* Use image recognition to find list of possible cars and their brands, models, and years
* Find VIN number given license plate number and state
* Find average market value of car given VIN number

https://api.carsxe.com/docs  


## Image Recognition
Input: url or base64 string of image of car  
Output: array of car info and its success status

Example search:

`POST /whatcaristhat?key=<CarsXE_API_Key>  HTTP/1.1`  
`Host: http://api.carsxe.com`  
`Content-Type: text/plain`  
`https://upload.wikimedia.org/wikipedia/commons/4/44/2019_Acura_RDX_A-Spec_front_red_4.2.18.jpg`  

Example return:

`{`  
    `"results": [{`  
        `"body_style": "SUV",`  
        `"confidence": "0.99",`  
        `"make": "Acura",`  
        `"model": "RDX",`  
        `"model_year": "2018"`   
    `},`  
    `{`  
        `"body_style": "SUV",`  
        `"confidence": "0.00",`  
        `"make": "Acura",`  
        `"model": "RDX",`  
        `"model_year": "2015"`  
    `},{...}]`  
`}`  

## Finding VIN by License Plate
Input: url or base64 string of image of license plate  
Output: JSON of car info including VIN number

Example search:
`Get http://api.carsxe.com/platedecoder?key=<CarsXE_API_Key>&plate=36619HT&state=MD&format=json`  


## Average market value 
Input: VIN number and (optional) data format  
Output: JSON of various price info including retail price

Example search:
`Get http://api.carsxe.com/marketvalue?key=<CarsXE_API_Key>&vin=1FT8X3BT0BEA61538&format=json`  
