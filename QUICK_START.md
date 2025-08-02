# CivicTrack Backend - Quick Start Guide

## 🚀 Quick Setup (5 minutes)

### 1. Prerequisites
- Node.js (v14+) installed
- MongoDB running locally or MongoDB Atlas account
- Git

### 2. Installation
```bash
# Clone and navigate to project
cd Plouton-master

# Install dependencies
npm install

# Copy environment file
cp env.example .env
```

### 3. Configuration
Edit `.env` file:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/civictrack
JWT_SECRET=your-secret-key-here
```

### 4. Database Setup
```bash
# Start MongoDB (if local)
mongod

# Seed database with initial data
npm run seed
```

### 5. Start Server
```bash
# Development mode
npm run dev

# Production mode
npm start
```

## ✅ Verification

### Test Health Endpoint
```bash
curl http://localhost:5000/api/v1/health
```

### Test Admin Login
```bash
curl -X POST http://localhost:5000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@civictrack.com","password":"admin123"}'
```

## 📱 Android Integration

### Base URL for Retrofit
```kotlin
private const val BASE_URL = "http://10.0.2.2:5000/api/v1/" // Android Emulator
// or
private const val BASE_URL = "http://your-server-ip:5000/api/v1/" // Real device
```

### Example API Call
```kotlin
@GET("issues/nearby")
suspend fun getNearbyIssues(
    @Query("lat") lat: Double,
    @Query("lng") lng: Double,
    @Query("radius") radius: Int = 5
): ApiResponse<List<Issue>>
```

## 🔧 Common Issues

### MongoDB Connection Error
- Ensure MongoDB is running
- Check connection string in `.env`
- For Atlas: Use connection string from MongoDB Atlas dashboard

### Port Already in Use
```bash
# Change port in .env
PORT=5001
```

### Permission Denied (uploads folder)
```bash
# Create uploads directory
mkdir uploads
chmod 755 uploads
```

## 📊 Default Admin Account
- **Email**: admin@civictrack.com
- **Password**: admin123
- **Role**: Admin

## 🧪 Testing with Postman
1. Import `postman_collection.json`
2. Set environment variable `base_url` to `http://localhost:5000/api/v1`
3. Run login request to get JWT token
4. Set `auth_token` environment variable with the token
5. Test all endpoints

## 📁 Project Structure
```
Plouton-master/
├── config/          # Database configuration
├── controllers/     # Request handlers
├── middleware/      # Authentication, upload, error handling
├── models/          # MongoDB schemas
├── routes/          # API route definitions
├── utils/           # Utility functions
├── uploads/         # Image uploads directory
├── server.js        # Main server file
├── package.json     # Dependencies and scripts
└── README.md        # Full documentation
```

## 🚀 Production Deployment

### Environment Variables
```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/civictrack
JWT_SECRET=your-super-secure-production-secret
```

### PM2 Deployment
```bash
npm install -g pm2
pm2 start server.js --name civictrack
pm2 save
pm2 startup
```

## 📞 Support
- Check the full README.md for detailed documentation
- Review API endpoints in the Postman collection
- Check server logs for error details 