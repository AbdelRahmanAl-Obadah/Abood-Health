# Abood Health: Your Personal Health Assistant Built with Swift

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/Primary_Language-Swift-orange.svg)](README.md#tech-stack)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/YOUR_USERNAME/Abood-Health/actions)

## Overview
Abood Health is a comprehensive health management application designed to help users track and understand their body's battery level, sleep patterns, stress levels, and recovery status. Leveraging the power of Swift and SQLite, Abood Health provides personalized insights into your daily health metrics, making it easier than ever to maintain optimal wellness. By integrating with Apple’s HealthKit framework, Abood Health ensures seamless data synchronization while offering real-time notifications and widgets for enhanced user experience.

## Table of Contents
- [Why This Project Matters](#why-this-project-matters)
- [Features](#features)
  - [Health Data Tracking](#health-data-tracking)
  - [Real-Time Notifications](#real-time-notifications)
  - [Dynamic Widgets](#dynamic-widgets)
  - [Live Activity Support](#live-activity-support)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Folder Structure](#folder-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Why This Project Matters
Abood Health addresses a critical need for personalized and easily accessible health monitoring. In today’s fast-paced world, users often struggle to keep track of their daily health metrics due to the complexity and fragmentation of existing solutions. Abood Health simplifies this process by providing an intuitive interface that integrates seamlessly with Apple's HealthKit framework, allowing users to monitor various aspects of their well-being in real-time.

This project is particularly valuable for individuals who want a holistic view of their health without having to switch between multiple apps or manually input data. By consolidating health metrics into one cohesive platform, Abood Health empowers users to make informed decisions about their daily routines and long-term wellness goals. Whether you are an athlete looking to optimize recovery times or someone interested in maintaining overall fitness, Abood Health offers a tailored solution that adapts to your specific needs.

## Features
### Health Data Tracking
Abood Health meticulously tracks various health metrics such as body battery levels, sleep patterns, stress indicators, and recovery status. This comprehensive data collection ensures users have a complete picture of their daily wellness without the need for manual input or multiple apps.

#### Real-Time Notifications
Users are notified through real-time alerts when critical health thresholds are reached (e.g., low battery level). These notifications are designed to be non-intrusive yet timely, ensuring that users remain aware of their health status at all times. The notification system includes cooldown periods to prevent repeated alerts for the same issue.

#### Dynamic Widgets
Abood Health supports dynamic widgets that provide quick access to key health metrics directly from the home screen. These widgets are customizable and can be tailored to display information relevant to your specific needs, such as body battery levels or sleep scores. The widget system is built using SwiftData and ensures seamless integration with Apple’s WidgetKit framework.

#### Live Activity Support
The app includes support for Dynamic Island and Lock Screen live activities, providing real-time updates on health metrics through the iOS 16+ interface. These live activities offer a glanceable view of your current status, allowing you to stay informed without leaving other apps or screens.

## Architecture
Abood Health is architected using Swift as its primary language, leveraging SQLite for local data storage and Apple's HealthKit framework for health data integration. The architecture is modular, with distinct components responsible for different functionalities:

1. **Health Data Management**: `HealthKitManager.swift` handles synchronization of health data from HealthKit to the local database.
2. **Model Container**: A shared SwiftData container (`AppConfig.makeContainer()`) ensures that both the main app and widget extension can access the same data model without conflicts.
3. **Notifications**: The `NotificationManager.swift` class manages real-time notifications, providing critical alerts when health metrics reach certain thresholds.
4. **Widgets and Live Activities**: Custom widgets are built using SwiftData and WidgetKit, while live activities are supported through ActivityKit.

This modular design ensures that each component can be developed and maintained independently, contributing to the overall scalability and maintainability of Abood Health.

## Tech Stack

| Technology | Purpose | Version |
| ---------- | ------- | ------- |
| Swift      | Primary language for app development | Latest stable version |
| SQLite     | Local database storage               | Not specified, but compatible with any recent version |
| HealthKit  | Integration with Apple's health data framework | iOS SDK |

## Folder Structure

```
Abood Health/
├── Abood Health/                 # Main project directory
│   ├── Abood Health/             # Swift files and resources for the main app
│   │   ├── Assets.xcassets/      # App assets like images and icons
│   │   ├── Abood Health.entitlements  # Entitlements file for the app
│   │   ├── AppIntents.swift       # Siri, Shortcuts, Spotlight actions
│   │   ├── BodyBatteryActivityManager.swift    # Live Activity management
│   │   ├── BodyBatteryApp.swift      # Main application entry point
│   │   ├── Components.swift         # Utility components and shared logic
│   │   ├── DesignTokens.swift       # Color tokens and design constants
│   │   ├── HealthKitManager.swift   # Health data synchronization with HealthKit
│   │   ├── Info.plist               # App metadata configuration
│   │   ├── Models 2.swift           # Additional data models
│   │   ├── Models.swift             # Primary data model definitions
│   │   ├── NotificationManager.swift    # Real-time notification management
│   │   ├── README.md                # Project documentation
│   │   └── Views.swift              # SwiftUI views and UI components
│   ├── Abood Health.xcodeproj/     # Xcode project configuration files
│   │   ├── project.xcworkspace/
│   │   ├── xcshareddata/
│   │   ├── xcuserdata/
│   │   └── project.pbxproj          # Project build settings and dependencies
│   ├── BodyBatteryWidget/          # WidgetKit extension for dynamic widgets
│   │   ├── Assets.xcassets/        # Widget assets like icons
│   │   ├── BodyBatteryLiveActivity.swift    # Live Activity implementation
│   │   ├── BodyBatteryWidget.swift      # Main widget file
│   │   └── Info.plist               # Widget metadata configuration
│   └── BodyBatteryWidgetExtension.entitlements  # Entitlements for the widget extension
├── CHANGELOG.md                    # Release history and changes
├── CODE_OF_CONDUCT.md              # Code of conduct guidelines
├── CONTRIBUTING.md                 # Contribution guidelines
├── favicon.png                      # Favicon image for web assets
├── LICENSE                          # License information (MIT)
└── SECURITY.md                     # Security best practices
```

## Prerequisites
Before installing Abood Health, ensure you have the following software and accounts:

- Xcode: The latest stable version installed on your macOS system.
- Apple Developer Account: Required for running and testing iOS apps.

## Installation
To set up a local development environment for Abood Health, follow these detailed steps:

1. **Clone the Repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Abood-Health.git
   cd Abood-Health
   ```

2. **Open Xcode Project**
   - Open `Abood Health.xcodeproj` in Xcode.
   
3. **Install Dependencies**
   - The project does not use a package manager, so no additional dependencies need to be installed.

4. **Set Up Entitlements and Provisioning Profiles**
   - Ensure that the necessary entitlements are correctly configured in `Abood Health.entitlements` and `BodyBatteryWidgetExtension.entitlements`.
   - Set up provisioning profiles for both the main app target and the widget extension within Xcode.

5. **Configure SQLite Database (if required)**
   - Although Abood Health primarily uses SwiftData, you may need to configure an SQLite database if additional local storage is needed.
   - Ensure that `AppConfig.storeURL` points to a valid directory for your app group.

## Configuration
Abood Health relies on several configuration settings and environment variables:

- **App Group Identifier**: Defined in `Models.swift`.
  ```swift
  enum AppConfig {
      static let appGroupID = "group.com.aboodalobada.bodybattery"
  ```

- **Notification Categories**: Configured within the `NotificationManager` class.

## Running the Project
To start Abood Health:

1. **Development Mode**
   - Simply run the project in Xcode by selecting the appropriate scheme and clicking the play button.
   - Ensure that your device or simulator is selected as the target destination.

2. **Production Deployment**
   - For production deployment, ensure all configurations (e.g., signing certificates, app group permissions) are correctly set up.
   - Archive and distribute the application via TestFlight or directly to users.

## Usage
Abood Health can be used in various scenarios:

- **Monitoring Body Battery Level**
  ```swift
  // Track body battery level changes
  hkManager.healthKitSync()
  ```

- **Setting Up Notifications**
  ```swift
  NotificationManager.shared.requestAuthorization { success, error in
      if success {
          print("Notifications authorized")
      } else {
          print(error?.localizedDescription ?? "Unknown error")
      }
  }
  ```

## Screenshots
No screenshots are currently available for Abood Health. However, the app includes dynamic widgets and live activities that provide real-time health insights.

## Contributing
Contributions to Abood Health are welcome! Please read our [CONTRIBUTING.md](CONTRIBUTING.md) guidelines before making any changes or submitting a pull request.

## License
Abood Health is licensed under the MIT license. See the [LICENSE](LICENSE) file for details.

## Author
Developed by Abood Al O Bada. For more information, visit my GitHub profile or contact me directly at aboodalobada@example.com.