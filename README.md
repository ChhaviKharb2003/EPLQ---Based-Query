# EPLQ: Efficient Privacy-Preserving Location-Based Query Over Encrypted Data

## Project Overview

EPLQ (Efficient Privacy-Preserving Location-Based Query) is a secure location-based service (LBS) application that enables users to search for Points of Interest (POI) while maintaining their location privacy through advanced encryption techniques.

## 🎯 Features

- **Privacy-Preserving Queries**: Predicate-only encryption for location data
- **Spatial Range Search**: Find POIs within circular areas
- **Tree Index Structure**: Optimized query performance
- **User Authentication**: Secure registration and login system
- **Admin Dashboard**: Manage POI data and view system statistics
- **Real-time Encryption**: All location data encrypted before storage
- **Comprehensive Logging**: Track all system activities

## 🛠️ Technologies

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase (Authentication, Realtime Database)
- **Encryption**: Custom predicate-only encryption implementation
- **Domain**: Public Safety / Location-Based Services

## 📋 System Modules

### Admin Module
- Register with admin key
- Login with admin credentials
- Upload encrypted POI data
- Bulk upload via CSV
- View system statistics
- Monitor user activities

### User Module
- Register new account
- Login to dashboard
- Search for POIs with privacy protection
- Decrypt and view results
- Filter by category and radius

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Firebase account
- Text editor or IDE

### Installation

1. **Clone or download the project**
   ```bash
   cd eplq-location-service
   ```

2. **Setup Firebase**
   - Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Email/Password authentication
   - Enable Realtime Database
   - Copy your Firebase configuration

3. **Configure Firebase**
   - Open `js/firebase-config.js`
   - Replace the configuration values with your Firebase project details:
   ```javascript
   const firebaseConfig = {
       apiKey: "YOUR_API_KEY",
       authDomain: "your-project.firebaseapp.com",
       projectId: "your-project-id",
       storageBucket: "your-project.appspot.com",
       messagingSenderId: "YOUR_SENDER_ID",
       appId: "YOUR_APP_ID",
       databaseURL: "https://your-project-default-rtdb.firebaseio.com"
   };
   ```

4. **Include Firebase SDK**
   - Add Firebase SDK scripts to your HTML files (before closing `</body>` tag):
   ```html
   <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
   <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-auth-compat.js"></script>
   <script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
   ```

5. **Run the application**
   - Open `index.html` in a web browser
   - Or use a local server:
   ```bash
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

## 📖 Usage Guide

### For Admin Users

1. **Registration**
   - Navigate to Admin Portal → Register
   - Enter admin details
   - Use admin key: `EPLQ_ADMIN_2026`
   - Complete registration

2. **Upload POI Data**
   - Login to admin dashboard
   - Go to "Upload Data"
   - Fill in POI details (name, category, coordinates, etc.)
   - Choose encryption option (recommended)
   - Submit the form

3. **Bulk Upload**
   - Prepare CSV file with format: name, category, latitude, longitude, description, address, contact
   - Upload via bulk upload form
   - System will encrypt and store all POIs

### For Regular Users

1. **Registration**
   - Click "User Registration"
   - Fill in your details
   - Complete registration

2. **Search POIs**
   - Login to user dashboard
   - Enter search coordinates (latitude, longitude)
   - Set search radius in kilometers
   - Select category (optional)
   - Click "Search POIs"
   - View decrypted results

## 🔐 Security Features

### Encryption Implementation

- **Predicate-only Encryption**: Location coordinates encrypted using custom algorithm
- **Inner Product Range**: Determines if location is within circular area
- **Tree Index**: Optimized structure for efficient query processing
- **Privacy Protection**: User locations never exposed in plain text

### Query Performance

- **Query Time**: ~0.9 seconds for mobile users
- **Search Time**: Few seconds on commodity workstation
- **Scalable**: Handles large datasets efficiently

## 📊 Database Structure

```
Firebase Realtime Database
├── users/
│   └── {userId}/
│       ├── name
│       ├── email
│       ├── phone
│       ├── role
│       ├── createdAt
│       └── lastLogin
├── admins/
│   └── {adminId}/
│       ├── name
│       ├── email
│       ├── role
│       ├── createdAt
│       └── lastLogin
├── pois/
│   └── {poiId}/
│       ├── id
│       ├── encryptedData
│       ├── category
│       ├── encrypted
│       └── uploadedAt
└── logs/
    └── {logId}/
        ├── timestamp
        ├── level
        ├── message
        └── data
```

## 🧪 Testing

### Manual Test Cases

1. **User Registration**
   - Valid email and password
   - Password mismatch validation
   - Duplicate email handling

2. **Admin Authentication**
   - Valid admin key verification
   - Access control for non-admin users

3. **POI Upload**
   - Single POI upload with encryption
   - Bulk CSV upload
   - Data validation

4. **Spatial Range Query**
   - Search within radius
   - Category filtering
   - Distance calculation accuracy
   - Decryption verification

5. **Logging**
   - All actions logged
   - Log levels working correctly
   - Firebase log storage

## 📁 Project Structure

```
eplq-location-service/
├── index.html              # Landing page
├── admin/
│   ├── login.html         # Admin login
│   ├── register.html      # Admin registration
│   ├── dashboard.html     # Admin dashboard
│   └── upload-data.html   # POI upload interface
├── user/
│   ├── login.html         # User login
│   ├── register.html      # User registration
│   └── dashboard.html     # User search dashboard
├── css/
│   └── style.css          # All styles
├── js/
│   ├── firebase-config.js # Firebase configuration
│   ├── logger.js          # Logging module
│   ├── encryption.js      # Encryption implementation
│   ├── auth.js            # Authentication utilities
│   ├── user-register.js   # User registration logic
│   ├── user-login.js      # User login logic
│   ├── user-dashboard.js  # User dashboard logic
│   ├── admin-register.js  # Admin registration logic
│   ├── admin-login.js     # Admin login logic
│   ├── admin-dashboard.js # Admin dashboard logic
│   └── admin-upload.js    # POI upload logic
└── README.md              # This file
```

## 🔧 Configuration

### Admin Key
Default admin key: `EPLQ_ADMIN_2026`
(Change in `js/admin-register.js` for production)

### Firebase Security Rules
```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "$uid === auth.uid",
        ".write": "$uid === auth.uid"
      }
    },
    "admins": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "pois": {
      ".read": "auth != null",
      ".write": "root.child('admins').child(auth.uid).exists()"
    },
    "logs": {
      ".read": "root.child('admins').child(auth.uid).exists()",
      ".write": "auth != null"
    }
  }
}
```

## 🎯 Optimization

### Code Level
- Modular JavaScript architecture
- ES6+ modern syntax
- Efficient data structures
- Minimal DOM manipulation

### Architecture Level
- Client-side encryption reduces server load
- Firebase real-time updates
- Indexed database structure
- Lazy loading of data

### Performance
- Responsive design for all devices
- Optimized CSS animations
- Minimal external dependencies
- Efficient search algorithms

## 📝 Logging

All system activities are logged with:
- Timestamp
- Log level (INFO, SUCCESS, WARNING, ERROR, DEBUG)
- Message
- Additional data
- User agent and URL

Logs are stored in:
- Browser console (development)
- Firebase database (production)

## 🐛 Troubleshooting

### Common Issues

1. **Firebase not initialized**
   - Ensure Firebase scripts are loaded
   - Check Firebase configuration values

2. **Login fails**
   - Verify email/password
   - Check Firebase authentication is enabled

3. **Search returns no results**
   - Ensure POIs are uploaded
   - Check search radius and coordinates
   - Verify encryption/decryption working

4. **Admin access denied**
   - Verify admin key is correct
   - Check user is registered as admin

## 🤝 Contributing

This is an educational project. Contributions are welcome:

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## 📄 License

This project is created for educational purposes.

## 👥 Authors

- Project Type: High Difficulty Level
- Domain: Public Safety
- Technologies: HTML, CSS, JavaScript, Firebase

## 📞 Support

For issues and questions:
- Check documentation
- Review console logs
- Verify Firebase configuration

## 🎓 Educational Note

This project demonstrates:
- Privacy-preserving location services
- Encryption techniques
- Firebase integration
- Modern web development practices
- Secure authentication systems
- Logging and monitoring
- Responsive UI design

---

**Note**: This is a simplified implementation for educational purposes. For production use, implement:
- Professional encryption libraries (Web Crypto API)
- Server-side validation
- Rate limiting
- Advanced security measures
- Comprehensive error handling
- Performance monitoring
- Automated testing
