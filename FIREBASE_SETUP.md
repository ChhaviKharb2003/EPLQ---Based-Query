# Firebase Setup Guide for EPLQ

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Enter project name: `eplq-location-service`
4. Accept terms and click "Continue"
5. Disable Google Analytics (optional) or configure it
6. Click "Create Project"
7. Wait for project to be created

## Step 2: Enable Authentication

1. In Firebase Console, click on "Authentication" in the left sidebar
2. Click "Get Started"
3. Go to "Sign-in method" tab
4. Enable "Email/Password" provider:
   - Click on "Email/Password"
   - Toggle "Enable"
   - Click "Save"

## Step 3: Setup Realtime Database

1. In Firebase Console, click on "Realtime Database" in the left sidebar
2. Click "Create Database"
3. Choose location (e.g., us-central1)
4. Start in **Test mode** for development:
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
   ⚠️ **Warning**: This is insecure. Change to production rules later.

5. Click "Enable"

## Step 4: Get Firebase Configuration

1. Click on the gear icon ⚙️ next to "Project Overview"
2. Select "Project Settings"
3. Scroll down to "Your apps" section
4. Click on the web icon `</>`
5. Register your app:
   - App nickname: `EPLQ Web App`
   - Don't check "Firebase Hosting"
   - Click "Register app"

6. Copy the Firebase configuration object:
   ```javascript
   const firebaseConfig = {
     apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "123456789012",
     appId: "1:123456789012:web:xxxxxxxxxxxxx",
     databaseURL: "https://your-project-default-rtdb.firebaseio.com"
   };
   ```

## Step 5: Configure Your Application

1. Open `js/firebase-config.js` in your project
2. Replace the configuration with your values:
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

## Step 6: Add Firebase SDK to HTML Files

Add these script tags **before** your custom JavaScript modules in ALL HTML files (before closing `</body>` tag):

```html
<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.0/firebase-database-compat.js"></script>
```

## Step 7: Setup Security Rules (Production)

After testing, update your Realtime Database rules for security:

1. Go to "Realtime Database" → "Rules" tab
2. Replace with these secure rules:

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
      "$uid": {
        ".read": "auth != null",
        ".write": "$uid === auth.uid || root.child('admins').child(auth.uid).exists()"
      }
    },
    "pois": {
      ".read": "auth != null",
      ".write": "root.child('admins').child(auth.uid).exists()"
    },
    "logs": {
      ".read": "root.child('admins').child(auth.uid).exists()",
      ".write": "auth != null",
      ".indexOn": ["timestamp", "level"]
    }
  }
}
```

3. Click "Publish"

## Step 8: Test Firebase Connection

1. Open your application in a browser
2. Open browser console (F12)
3. You should see: "Firebase initialized successfully"
4. Try registering a user
5. Check Firebase Console → Authentication to see the new user
6. Check Realtime Database to see stored data

## Step 9: Database Indexes (Optional but Recommended)

For better query performance, add indexes:

1. Go to "Realtime Database" → "Rules" tab
2. Add indexing rules:

```json
{
  "rules": {
    "pois": {
      ".indexOn": ["category", "uploadedAt"]
    },
    "logs": {
      ".indexOn": ["timestamp", "level"]
    }
  }
}
```

## Step 10: Configure CORS (If Using Custom Domain)

If you're hosting on a custom domain:

1. Go to "Authentication" → "Settings" → "Authorized domains"
2. Add your domain (e.g., `mydomain.com`)

## Common Issues & Solutions

### Issue: "Firebase not defined"
**Solution**: Make sure Firebase SDK scripts are loaded before your application scripts.

### Issue: "Permission denied"
**Solution**: Check your database rules. Start with test mode rules, then apply secure rules.

### Issue: "Auth domain not configured"
**Solution**: Check that `authDomain` in your config matches your Firebase project.

### Issue: "Database URL not found"
**Solution**: Ensure you've created a Realtime Database and added the `databaseURL` to your config.

## Testing Checklist

- [ ] Firebase project created
- [ ] Email/Password authentication enabled
- [ ] Realtime Database created
- [ ] Configuration copied to `firebase-config.js`
- [ ] Firebase SDK scripts added to HTML files
- [ ] Test user registration works
- [ ] Test user login works
- [ ] Test admin registration works
- [ ] Test POI upload works
- [ ] Test data appears in Firebase Console
- [ ] Security rules applied for production

## Additional Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Auth Guide](https://firebase.google.com/docs/auth/web/start)
- [Realtime Database Guide](https://firebase.google.com/docs/database/web/start)
- [Firebase Console](https://console.firebase.google.com/)

## Default Credentials for Testing

**Admin:**
- Email: `admin@eplq.com`
- Password: `admin123`
- Admin Key: `EPLQ_ADMIN_2026`

**Note**: Create these accounts manually after setting up Firebase.

---

**Important**: Keep your Firebase configuration secure. Don't commit sensitive keys to public repositories. Use environment variables for production deployments.
