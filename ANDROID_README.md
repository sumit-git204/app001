# CivicTrack Android App

A fully functional Android application for reporting and tracking civic issues in your local community. Built with Kotlin, Jetpack Compose, and modern Android development practices.

## 🚀 Features Implemented

### ✅ Core Features
- **Report an Issue** - Complete form with title, description, category, photos, and location
- **View Nearby Issues** - Only within 3-5 km radius with filtering
- **Map View** - Show issues as pins on Google Maps
- **Filter Issues** - By status, category, and distance
- **Status Updates** - Track issue progress with timeline
- **Flag Spam** - Hide reports flagged by multiple users

### ✅ Authentication & User Management
- User registration and login
- JWT token-based authentication
- User profile management
- Anonymous reporting option
- Role-based access (User/Admin)

### ✅ Location Services
- GPS location detection
- Automatic location updates
- Address geocoding
- Location permission handling

### ✅ Camera & Media
- Photo capture from camera
- Gallery image selection
- Multiple image upload support
- Image preview and management

### ✅ Modern UI/UX
- Material Design 3 components
- Dark/Light theme support
- Responsive design
- Bottom navigation
- Smooth animations and transitions

## 🛠️ Tech Stack

### Frontend
- **Kotlin** - Primary language
- **Jetpack Compose** - Modern UI toolkit
- **Material Design 3** - Design system
- **Navigation Compose** - Navigation
- **ViewModel & StateFlow** - State management

### Networking
- **Retrofit** - HTTP client
- **OkHttp** - Network interceptor
- **Gson** - JSON serialization
- **Coil** - Image loading

### Location & Maps
- **Google Maps SDK** - Map integration
- **Google Play Services Location** - GPS services
- **CameraX** - Camera functionality

### Architecture
- **MVVM** - Model-View-ViewModel
- **Repository Pattern** - Data layer
- **Dependency Injection** - Service locator
- **Coroutines** - Asynchronous programming

## 📱 Screens & Navigation

### Authentication Screens
- **Login Screen** - User authentication
- **Register Screen** - New user registration

### Main Screens
- **Home Screen** - List of nearby issues
- **Map Screen** - Issues displayed on map
- **Report Form** - Create new issue report
- **Issue Detail** - Detailed view of specific issue
- **Filter Screen** - Filter issues by criteria
- **Profile Screen** - User profile and settings

## 🔧 Setup Instructions

### Prerequisites
- Android Studio Arctic Fox or later
- Android SDK 26+ (API level 26)
- Google Maps API Key
- Backend server running (see backend README)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Plouton-master
   ```

2. **Configure Google Maps API**
   - Get API key from Google Cloud Console
   - Add to `AndroidManifest.xml`:
   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="your-maps-api-key-here" />
   ```

3. **Configure Backend URL**
   - Update `ApiClient.kt` with your server URL:
   ```kotlin
   private const val BASE_URL = "http://your-server-ip:5000/api/v1/"
   ```

4. **Build and Run**
   ```bash
   ./gradlew assembleDebug
   ```

## 📋 API Integration

### Base URL Configuration
```kotlin
// For Android Emulator
private const val BASE_URL = "http://10.0.2.2:5000/api/v1/"

// For Real Device
private const val BASE_URL = "http://your-server-ip:5000/api/v1/"
```

### Authentication
- JWT token-based authentication
- Automatic token refresh
- Secure token storage

### API Endpoints Used
- `POST /auth/login` - User login
- `POST /auth/register` - User registration
- `GET /categories` - Get issue categories
- `GET /issues/nearby` - Get nearby issues
- `POST /issues` - Create new issue
- `GET /issues/{id}` - Get issue details
- `POST /issues/{id}/flag` - Flag issue

## 🔐 Permissions

The app requires the following permissions:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

## 🎨 UI Components

### Material Design 3
- Cards, Chips, and Buttons
- TopAppBar and BottomNavigation
- FloatingActionButton
- Dialogs and Alerts
- Progress indicators

### Custom Components
- IssueCard - Display issue information
- BottomNavigation - Main navigation
- StatusLegendItem - Map legend
- ImagePicker - Photo selection

## 📊 State Management

### ViewModels
- **MainViewModel** - Authentication and user state
- **IssueViewModel** - Issue data and operations

### StateFlow
- Reactive state management
- UI state synchronization
- Error handling

## 🗺️ Map Features

### Google Maps Integration
- Custom markers for issues
- Status-based marker colors
- Interactive map controls
- Location tracking

### Geospatial Features
- Radius-based issue filtering
- Distance calculations
- Location clustering (future)

## 📸 Camera Features

### CameraX Integration
- Photo capture
- Image preview
- Multiple image support
- Gallery integration

## 🔍 Filtering System

### Filter Options
- **Status**: Reported, In Progress, Resolved
- **Category**: Road Issues, Street Lights, etc.
- **Distance**: 1km, 3km, 5km, 10km, 15km

### Filter Implementation
- Real-time filtering
- Combined filters
- Filter persistence

## 🚨 Issue Flagging

### Flag System
- Spam detection
- Inappropriate content
- Duplicate reports
- Community moderation

## 📱 User Experience

### Navigation
- Bottom navigation bar
- Screen transitions
- Back navigation
- Deep linking support

### Error Handling
- Network error handling
- Permission requests
- Loading states
- Error messages

## 🧪 Testing

### Unit Tests
- ViewModel testing
- Repository testing
- API service testing

### UI Tests
- Screen navigation
- User interactions
- Form validation

## 🔄 Data Flow

1. **User Authentication** → Login/Register
2. **Location Detection** → Get user location
3. **Load Nearby Issues** → Fetch from API
4. **Display Issues** → List/Map view
5. **Report Issue** → Form submission
6. **Status Updates** → Real-time tracking

## 🚀 Performance Optimizations

- Lazy loading for images
- Efficient list rendering
- Background location updates
- Network request caching
- Memory management

## 🔧 Configuration

### Environment Variables
- API base URL
- Google Maps API key
- Upload file size limits
- Location update intervals

### Build Variants
- Debug - Development testing
- Release - Production build
- Staging - Pre-production testing

## 📈 Future Enhancements

- Push notifications
- Offline support
- Image compression
- Advanced filtering
- Social features
- Analytics dashboard

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make changes
4. Add tests
5. Submit pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the API documentation
- Review the backend README

## 🔗 Related Links

- [Backend API Documentation](../README.md)
- [API Endpoints](../postman_collection.json)
- [Quick Start Guide](../QUICK_START.md) 