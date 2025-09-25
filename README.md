# FoodHub Android

FoodHub is a comprehensive food delivery platform that connects customers, restaurants, and riders through a seamless mobile experience. The Android application is built using modern Android development practices and technologies.

## Features

### Customer App
- User authentication (Email, Google, Facebook)
- Restaurant browsing and searching
- Menu viewing and item selection
- Cart management
- Order tracking
- Payment integration (Stripe)
- Push notifications for order updates
- Location-based restaurant discovery


## Technical Stack

- **Language**: Kotlin
- **Architecture**: MVVM 
- **UI Framework**: Jetpack Compose
- **Dependency Injection**: Hilt
- **Networking**: Retrofit with OkHttp
- **Image Loading**: Coil
- **Authentication**: Google Sign-In, Facebook Login
- **Push Notifications**: Firebase Cloud Messaging
- **Location Services**: Google Play Services Location
- **Serialization**: Kotlinx Serialization


1. Project Setup and Architecture
2. Authentication Implementation
3. Restaurant Listing and Details
4. Cart Management
5. Order Processing
6. Payment Integration
7. Real-time Location Tracking
8. Push Notifications
9. Restaurant Dashboard
10. Rider App Features


## Screenshots

### Customer App
|   Login Screen   | Restaurant List |Restaurant Details|      Cart        |
|------------------|-----------------|------------------|------------------|
| <img src="docs/screenshots/customer_login.png" width="200"  alt="Login Screen"> | <img src="docs/screenshots/customer_restaurant_list.png" width="200"  alt="Restaurant List"> | <img src="docs/screenshots/customer_restaurant_details.png" width="200"  alt="Restaurant Details"> | <img src="docs/screenshots/customer_cart.png" width="200"  alt="Cart"> |


## Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/codewithfk/foodhub/
│   │   │   ├── data/           # Data layer (repositories, data sources)
│   │   │   ├── di/            # Dependency injection modules
│   │   │   ├── notification/  # Push notification handling
│   │   │   ├── ui/           # UI components and screens
│   │   │   ├── utils/        # Utility classes
│   │   │   └── FootHubApp.kt # Application class
│   │   └── res/              # Resources
│   └── test/                 # Unit tests
```

## Building the Project

### Prerequisites

- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17 or newer
- Firebase project setup

### Building Different Flavors

The project has one flavors: customer. To build each flavor: