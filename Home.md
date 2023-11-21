# Restaurant Near To Me

The application allows the users to review restaurants near their location such as the rating, services, foods… It also allows users to review their favorite choices, and the best recommendations, make a reservation, and book a dish of a restaurant in a convenient way.

#### Main features
1. Search and review restaurant information
1. Set favorite for restaurant and dish
1. Reserve at a favorite restaurant
1. Book a dish from a restaurant
1. View the restaurant location on the map

#### Screenshots
| | | | |
|----------|----------|----------|----------|
| <kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-17 at 06 21 01](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/1c4c2164-f85f-44f2-b500-71703145a295)</kbd> |<kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-17 at 06 24 47](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/bf5cdd81-d844-4fa4-b3b5-57e2852a638e)</kbd> | <kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-20 at 09 03 24](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/91e12242-a497-4f67-be1c-f09c97196fac)</kbd> |<kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-17 at 06 49 33](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/fc6b5be0-bc7b-41a8-8ad2-be78d394cda9)</kbd>  
|<kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-20 at 08 57 45](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/b31903ef-4be6-4718-ac30-ddc9fbcc876f)</kbd> | <kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-20 at 09 03 40](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/b94539be-750b-401a-94af-5b5c3a23f30c)</kbd> |<kbd>![Simulator Screenshot - iPhone 14 Pro - 2023-11-20 at 09 05 42](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/9468d3d5-1947-469e-a97a-045061b585cf)</kbd>|

### High level architechture
![level architecture](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/77d6bec2-e275-4245-90e8-b182831f3493)



Apply *Vertical Slice Architecture* to build the application. Componentization distinguishes meal and meal details, allowing independent modifications

* **Model:** Pure structs define object attributes, with the option to implement the DecodeDataProtocol for decoding data when necessary.
* **View:** Employs a ViewModel, injecting a suitable protocol to retrieve and present essential data on the screen.
* **ViewModel:** Receives a FetchProtocol from the View, utilizes the fetchData() method to obtain results, processes the outcomes, and publishes the final result to the views.
* **DataFetcher:** Defines logic related to data retrieval, implementing the FetchProtocol to retrieve data from various sources, including external systems, RESTful APIs, or local storage


#### Architecture pattern - MVVM 
![Screenshot 2023-11-21 at 8 01 30 AM](https://github.com/salmdoo/NearRestaurant-FrontEnd-iOS/assets/118146780/c4dd1583-d141-46f0-95aa-332142efb073)


#### Test Coverage
![Screenshot 2023-10-24 at 7 22 07 AM](https://github.com/phuongtdo93/NearRestaurant-FrontEnd/assets/118146780/240e6971-ff0a-4ae1-a26a-7645309c7820)


#### Technologies applied
* Language: Swift
* Platform: IOS
* Design pattern: MVVM, Singleton, Delegate and Observation
* Framework: SwiftUI, UIKit, MapKit, Core Data, Core Location
* Third-party: SDWebImage
* Technic: catching, multiple threading, unit test - XCTest (TDD)


