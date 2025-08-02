# CivicTrack Backend API

A comprehensive Node.js backend server for the CivicTrack Android application, built with Express.js and MongoDB. This API supports civic issue reporting, geospatial queries, user authentication, and administrative features.

## 🚀 Features

### Core Functionality
- **Issue Reporting**: Create and manage civic issues with location data
- **Geospatial Queries**: Find issues within specified radius using MongoDB geospatial indexes
- **Image Upload**: Support for multiple image uploads with validation
- **Status Tracking**: Track issue status changes with timestamps
- **Moderation**: Flag inappropriate content for admin review

### Authentication & Authorization
- **JWT Authentication**: Secure token-based authentication
- **Role-based Access**: User and admin roles with different permissions
- **Anonymous Reporting**: Allow issue creation without registration

### Administrative Features
- **User Management**: Ban/unban users, view user statistics
- **Content Moderation**: Review flagged issues, dismiss or remove content
- **Analytics Dashboard**: Comprehensive statistics and insights
- **Category Management**: CRUD operations for issue categories

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Plouton-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy the example environment file
   cp env.example .env
   
   # Edit .env with your configuration
   nano .env
   ```

4. **Database Setup**
   ```bash
   # Start MongoDB (if not running)
   mongod
   
   # Seed the database with initial data
   node utils/seeder.js
   ```

5. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

## 🔧 Configuration

### Environment Variables

Create a `.env` file with the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/civictrack

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# File Upload Configuration
MAX_FILE_SIZE=5242880
UPLOAD_PATH=./uploads

# CORS Configuration
CORS_ORIGIN=http://localhost:3000
```

## 📚 API Documentation

### Base URL
```
http://localhost:5000/api/v1
```

### Authentication Endpoints

#### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

#### Login User
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

#### Get User Profile
```http
GET /auth/profile
Authorization: Bearer <jwt-token>
```

### Issue Endpoints

#### Create Issue
```http
POST /issues
Content-Type: multipart/form-data

{
  "title": "Pothole on Main Street",
  "description": "Large pothole causing traffic issues",
  "category": "category-id",
  "lat": 40.7128,
  "lng": -74.0060,
  "address": "123 Main Street",
  "anonymous": false,
  "images": [file1, file2, ...]
}
```

#### Get Issues with Filters
```http
GET /issues?status=Reported&category=category-id&lat=40.7128&lng=-74.0060&radius=5&page=1&limit=20
```

#### Get Nearby Issues
```http
GET /issues/nearby?lat=40.7128&lng=-74.0060&radius=5
```

#### Get Single Issue
```http
GET /issues/:id
```

#### Update Issue Status
```http
PATCH /issues/:id/status
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "status": "In Progress",
  "note": "Work crew assigned"
}
```

#### Flag Issue
```http
POST /issues/:id/flag
Content-Type: application/json

{
  "reason": "spam",
  "description": "Duplicate issue"
}
```

### Category Endpoints

#### Get All Categories
```http
GET /categories
```

#### Create Category (Admin)
```http
POST /categories
Authorization: Bearer <admin-jwt-token>
Content-Type: application/json

{
  "name": "New Category",
  "description": "Description of the category",
  "icon": "icon-name",
  "color": "#ff6b6b"
}
```

### Admin Endpoints

#### Get Analytics
```http
GET /admin/analytics
Authorization: Bearer <admin-jwt-token>
```

#### Get Flagged Issues
```http
GET /admin/issues/flagged?page=1&limit=20
Authorization: Bearer <admin-jwt-token>
```

#### Ban User
```http
POST /admin/ban-user
Authorization: Bearer <admin-jwt-token>
Content-Type: application/json

{
  "userId": "user-id",
  "reason": "Violation of terms"
}
```

#### Resolve Flagged Issue
```http
POST /admin/issues/:id/resolve-flag
Authorization: Bearer <admin-jwt-token>
Content-Type: application/json

{
  "action": "dismiss",
  "reason": "False flag"
}
```

## 🗄️ Database Schema

### User Model
```javascript
{
  username: String,
  email: String,
  password: String (hashed),
  role: String (user/admin),
  isBanned: Boolean,
  isActive: Boolean,
  timestamps
}
```

### Issue Model
```javascript
{
  title: String,
  description: String,
  category: ObjectId,
  location: {
    type: Point,
    coordinates: [lng, lat],
    address: String
  },
  status: String (Reported/In Progress/Resolved),
  statusLogs: Array,
  images: Array,
  reportedBy: ObjectId,
  anonymous: Boolean,
  flags: Array,
  isFlagged: Boolean,
  isActive: Boolean,
  upvotes: Number,
  downvotes: Number,
  timestamps
}
```

### Category Model
```javascript
{
  name: String,
  description: String,
  icon: String,
  color: String,
  isActive: Boolean,
  timestamps
}
```

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcrypt for password security
- **Input Validation**: Comprehensive request validation
- **File Upload Security**: File type and size validation
- **CORS Protection**: Configurable cross-origin resource sharing
- **Rate Limiting**: Built-in protection against abuse

## 📊 Geospatial Features

- **2Dsphere Index**: Optimized geospatial queries
- **Radius Search**: Find issues within specified distance
- **Coordinate Validation**: Ensure valid latitude/longitude
- **Distance Calculation**: Haversine formula for accurate distances

## 🚀 Deployment

### Local Development
```bash
npm run dev
```

### Production Deployment
1. Set `NODE_ENV=production`
2. Configure MongoDB Atlas or production database
3. Set secure JWT secret
4. Configure CORS for your domain
5. Set up reverse proxy (nginx)
6. Use PM2 for process management

### Docker Deployment
```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

## 🧪 Testing

### Manual Testing with Postman

1. **Import the Postman collection** (see `postman_collection.json`)
2. **Set up environment variables**:
   - `base_url`: `http://localhost:5000/api/v1`
   - `auth_token`: JWT token from login

### API Testing Scripts
```bash
# Test health endpoint
curl http://localhost:5000/api/v1/health

# Test authentication
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@civictrack.com","password":"admin123"}'
```

## 📱 Android Integration

### Retrofit Configuration
```kotlin
// Base URL
private const val BASE_URL = "http://your-server:5000/api/v1/"

// Retrofit setup
val retrofit = Retrofit.Builder()
    .baseUrl(BASE_URL)
    .addConverterFactory(GsonConverterFactory.create())
    .build()
```

### Example API Calls
```kotlin
// Create issue
@POST("issues")
@Multipart
suspend fun createIssue(
    @Part("title") title: RequestBody,
    @Part("description") description: RequestBody,
    @Part("category") category: RequestBody,
    @Part("lat") lat: RequestBody,
    @Part("lng") lng: RequestBody,
    @Part images: List<MultipartBody.Part>
): ApiResponse<Issue>

// Get nearby issues
@GET("issues/nearby")
suspend fun getNearbyIssues(
    @Query("lat") lat: Double,
    @Query("lng") lng: Double,
    @Query("radius") radius: Int = 5
): ApiResponse<List<Issue>>
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the API documentation

## 🔄 Changelog

### v1.0.0
- Initial release
- Complete CRUD operations for issues
- Geospatial query support
- User authentication and authorization
- Admin dashboard and analytics
- Image upload functionality
- Moderation system 