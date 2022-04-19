## UI/UX Overview
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/UI_flow.png|alt=UI_flow]]
<br>
[Github Link](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars)
<br> <br> <br>

## Home
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/home1.png|alt=home_screen1]]
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/home2.png|alt=home_screen2]]
<br>
[Layout Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/res/layout/activity_home.xml)
<br>
[Activity Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/java/edu/umich/jakoba/kotlinChatter/HomeActivity.kt)
<br>
The home page design has two states. When the user first opens the app they are presented with three large buttons and a wall of text explaining what to do next. Without this text wall, it could be unclear what the purpose of the app is at first use. We found that users often did not understand the purpose of the app when first opening it. The identify vehicle button is initially grey to show the user that it is not yet clickable. Once the user captures or uploads an image from their phone, the view is populated with their image. Once this happens, the identify vehicle button turns red to let the user know the app is ready to identify their vehicle. The user will now be moved to the suggestion page. 
<br> <br>

## Suggestions
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/suggest1.png|alt=suggest_screen1]]
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/suggest2.png|alt=suggest_screen2]]
<br>
[Layout Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/res/layout/activity_suggest.xml)
<br>
[Activity Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/java/edu/umich/jakoba/kotlinChatter/SuggestActivity.kt)
<br>
The suggestion page has two states. Initially when the suggestion page is first opened, an API call is made to the backend to find the suggestions for possible vehicle matches. Because it can take a few seconds for the machine learning algorithm to process the image, a loading circle is displayed in place of the suggestion list. Once the suggestions have been received from the backend, the loading circle is removed and suggestion list is displayed. As a suggestion of the usability testing, we've added back and retake buttons to this page to allow the user to go back and reset their image or go back without resetting their image. There is also a retry button to rerun the API call in hopes of returning a different set of images and to tell the backend that the suggestions were not what the user expected. The suggestion list displays results in order of predicted accuracy by the machine learning algorithm. The user can now scroll through their potential vehicle matches and tap on a suggestion to be moved to the description page.
<br> <br>

## Vehicle Information
[[https://github.com/grantbarry29/The-Last-Group/blob/main/wiki_images/description.png|alt=description_screen]]
<br>
[Layout Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/res/layout/activity_description.xml)
<br>
[Activity Code](https://github.com/grantbarry29/The-Last-Group/blob/main/kotlinCars/kotlinCars/app/src/main/java/edu/umich/jakoba/kotlinChatter/DescriptionActivity.kt)
<br>
The user has now reached the final state of the application where they can inspect basic information about their selected vehicle. The description page is populated with the same image from the suggestions page as well as the few most important pieces of information about the car. First, we have the probability which states how confident the backend machine learning algorithm is that the match is correct. Next we have the name and year of the vehicle suggestion laid out clearly in the middle for visual significance. After this we can see the estimated price of the vehicle. Due to the nature of the application and the varying prices of used vehicles, we present a range of possible prices for this vehicle. This will give the user a better understanding of the market for the vehicle as opposed to a specific instance of the vehicle's cost. The user can now use the back button to return to the suggestion page or the retake picture button to return to the home page.
<br> <br>

