# Repositories

- Kotlin repository: [Android-App](https://github.com/ISIS3510-202410-Team14/Kotlin)

- Flutter repository: [Flutter Android App](https://github.com/ISIS3510-202410-Team14/Flutter)

# List of Implemented Features 

## Kotlin

- Authentication: The application implements an authentication system using Firebase Authentication on Android, providing security and convenience for users. This integration guarantees a robust login process adapted to different platforms. By using Firebase Authentication, the app ensures the protection of sensitive user data and simplifies the login flow, thereby improving the overall user experience.
- Register: The registration activity allows users to create new accounts in the application. By filling out the form with their name, email address, and password, users can register a personalized account that is uploaded to the Firebase database.
- Map with live location: The map shows markers for various relevant locations, such as universities and educational centers in different parts of the world. In addition, the map activity incorporates functionalities related to the user's location. By activating the location option, users can see their current position on the map
-Forms: the forms activity allows students place comments about the university's the are interested, with a login, this can activity can access by anyone, this feature is combined with caching and local storage, since it keeps the messages that the user is sending even without internet
- Microphone - Voice Search: The voice search activity allows users to search using voice commands instead of manually entering text. By accessing this functionality, users can activate their device's microphone to dictate the search they want to perform.
- University Information: This function allows you to enter the details of each university, observing information such as the requirements to apply for the exchange and the possibility of accessing its website.
- Comments System:
- Data analitycs - Counting people that ingress the app and counts people that access the requirements (BQ - Sprint 2):
- Data analitycs - Counting response time average for the login (BQ - Sprint 3)
- Data analytics - Tracking University Favorites (BQ - Sprint 3)

## Flutter


# Business Questions
## Kotlin
Type 1 - App's Telemetry:
How long is the login response time to enter the main screen of the application? (Juan Lora)

Type 2 - Direct user experience improvement:
How many times has each university been favorited by users within the app, and can we use this data to tailor recommendations or provide personalized updates? (Angel Angarita)

# Eventual Connectivity Strategies
## Kotlin
As it is necessary to have eventual connectivity strategies for the entire application, we will make an explanation based on its functionalities and/or views, giving details of what we applied and how it was done.

- Authenticaction Feature: For login, an online first strategy is implemented, followed by a cache implementation based on the shared preferences structure. Basically, when you start the application and log in with an internet connection, this user session is saved in the cache. When the connection is lost, the user can continue browsing their session without having to log in again thanks to the information being temporarily stored in the cache. Once the connection is recovered, the user's login information is removed from the cache with the same shared preferences model.
In the event that from the beginning of the application the user does not have an internet connection, if he tries to log in he will see a "network error" message but will have the possibility of using the next time button to navigate the application without problem.

- Register Feature: For registration, the same strategy is followed as for authentication, in this case, if the user does not have an internet connection and tries to register in the application, when they finish completing the form and click the register button they will see a message that tells them notifies that your information was collected and that it will be processed as soon as you regain your internet connection. The registration information of the user form is saved thanks to the shared preferences structure in the temporary cache. Subsequently, as soon as the connection is recovered, the user will see a loading symbol that will indicate the processing of the information and will take them to the login so they can log in with the credentials they just entered. When this occurs, the information is automatically removed from the cache by clearing it.

- University Information: This functionality follows an always online strategy because the information about the universities and their images are brought from the database to the home of the application and to the detailed view of each university. Taking this into account, we decided to add a favorites list associated with the registered user, in which when the user marks a university as a favorite, the related information is saved locally on the device, in such a way that, if the user loses the connection at any time You will be able to access the information of the universities that you have marked as favorites without any problem and when you recover the connection all the universities available for the exchange will be reloaded.

- Map: In the case of the map, this is a functionality that uses the Google Maps API, therefore, the strategy in this case is that once the user enters the application with an internet connection and accesses the map, the locations of The universities are saved in the temporary cache and likewise with the current location, the last one that was when the user had a connection was recorded. By losing the internet then, the user can access the map again and view the locations without any problem. Once the connection is restored, all the information in the temporary cache is deleted. In this case there is no particular cache structure, since being the Google Maps API there is an integration  that allows the data to be saved.

- Microphone Search: For voice search with the activation of the device's microphone sensor, this use is done through integration with Google services, therefore when the user does not have a connection they can see on the screen that this condition is marked and therefore so you can't use the same one. In this way, to address the eventual connectivity scenario, in this case it goes hand in hand with the list offered of universities to go on exchange, which is displayed in the same search bar of the microphone. This information remains loaded despite not having an internet connection because these university names are saved locally thanks to the Android API used to activate this sensor.

- Comments System:
# Local Storage Strategy

## Kotlin
- University Information: In the DefaultApp class of the application, Room database is initialized to manage local storage of favorited university data, ensuring robust offline access and improved performance. By storing details such as university names, images and IDs, the app allows users to access and interact with this data even without an internet connection. Changes made to data, like updating favorite statuses, are persisted locally, ensuring data integrity and consistency across app sessions. To keep the local data up-to-date with the backend, implementing a synchronization mechanism that aligns the local database with remote updates whenever the device is online could further optimize the user experience. This strategic use of Room as part of the local storage solution significantly contributes to the app’s functionality, especially in environments with unreliable internet connectivity.

# Multi-threading Strategy
## Kotlin
- Authentication/Register: For the authentication and registration functionalities, we decided to use a "thread" that runs these processes in a separate thread from the main UI thread. This is done to avoid blocking the main thread while performing heavier tasks such as authenticating with Firebase.
Thread operation:
Thread Start: When the user clicks the login button, a new Thread is started. This Thread is responsible for authenticating with Firebase.
Executing Authentication: Within the Thread, we call the authentication function with firebase, to log in with the email and password provided by the user. This operation may take some time, especially if the network is slow.
Result Handling: Once the authentication is completed (whether successful or failed), the result is handled in the Thread thread. If authentication is successful, the user is redirected to the main view. If authentication fails, an error message is displayed to the user.

# Caching Strategy
## Kotlin
- Authentication Feature: To manage the temporary cache during authentication, the shared preferences structure is used where we store the name, email and password of the user in question to maintain the session in case the internet connection is lost. Additionally, we use a function to verify when the network is available or not, to proceed with saving the data in the cache and also deleting it when the internet connection exists.
- Register Feature: Following the same logic applied with authentication, here we also use the shared preferences structure to save the values of the name, email and password fields of the form that the user sends. As soon as the registration button is pressed, the same function is activated to check the availability of the connection through the ConnectivityManager instance and the check is returned. If this network access capacity does not exist, the information is then saved in the temporary cache and the user is notified that it will be processed for registration as soon as the Internet connection is resumed.

# Ethics