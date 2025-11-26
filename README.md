# 🗺️ Customer Interest Tracking System - Multi-Role Map Application

A comprehensive React Native/Expo app with Firebase backend featuring role-based authentication, interactive maps, and user management.

## ✨ Features

### 🔐 Authentication
- Email/password authentication with Firebase
- Role-based access control (User/Admin)
- Persistent login sessions
- Automatic role-based navigation

### 👤 User Features
- **Interactive Maps**: View locations with custom markers
- **Favorites**: Save and manage favorite locations
- **Preferences**: Customize app theme, notifications, and privacy settings
- **Profile Management**: View and edit user profile

### 👨‍💼 Admin Features
- **Dashboard**: Analytics and user statistics
- **User Management**: View users, change roles
- **Promotions**: Create and manage promotional content
- **Settings**: Admin-specific configuration

### 🌐 Platform Support
- **iOS & Android**: Full native functionality with maps
- **Web**: Responsive design with map fallback

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- Expo CLI (`npm install -g expo-cli`)
- Firebase project

### Installation

1. **Clone and install dependencies**:
   ```bash
   git clone <your-repo>
   cd customer-interest-tracking-system
   npm install
   ```

2. **Firebase Setup**:
   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
   - Enable Authentication (Email/Password provider)
   - Enable Firestore Database
   - Get your config from Project Settings > General > Your apps

3. **Configure Firebase**:
   Update `config/firebase.ts` with your Firebase credentials:
   ```typescript
   const firebaseConfig = {
     apiKey: "your-api-key",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "your-sender-id",
     appId: "your-app-id"
   };
   ```

4. **Start the development server**:
   ```bash
   npm start
   ```

5. **Run on your preferred platform**:
   ```bash
   # Android
   npm run android
   
   # iOS  
   npm run ios
   
   # Web
   npm run web
   ```

## 🔧 Firebase Configuration

Update `config/firebase.ts` with your actual Firebase project credentials:

```typescript
const firebaseConfig = {
  apiKey: "your-api-key",
  authDomain: "your-project.firebaseapp.com", 
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "your-sender-id",
  appId: "your-app-id"
};
```

## 📱 Testing the App

1. **Start the development server**: `npm start`
2. **Create test accounts**:
   - Sign up with "Admin" role for admin features
   - Sign up with "User" role for user features
3. **Test on mobile** for full map functionality
4. **Test on web** to see the responsive design

The app automatically navigates users to their role-specific dashboard after login!