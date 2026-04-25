# Google OAuth Setup - Quick Guide

## 🚀 Quick Start

### 1. Install Dependencies (Already Done ✅)
```bash
composer require laravel/socialite
```

### 2. Get Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable **Google+ API**
4. Create **OAuth 2.0 Client ID**:
   - Application type: Web application
   - Authorized redirect URIs: `http://127.0.0.1:8000/auth/google/callback`
5. Copy **Client ID** and **Client Secret**

### 3. Update .env File

Add these lines to your `.env` file:

```env
GOOGLE_CLIENT_ID=your-client-id-here
GOOGLE_CLIENT_SECRET=your-client-secret-here
GOOGLE_REDIRECT_URL=http://127.0.0.1:8000/auth/google/callback
```

### 4. Clear Config Cache

```bash
php artisan config:clear
```

### 5. Test It!

1. Visit `http://127.0.0.1:8000/login`
2. Click **"Login dengan Google"**
3. Select your Google account
4. Complete your profile (location & bio)
5. Start swapping! 🎉

---

## 📋 How It Works

1. **User clicks "Login dengan Google"** → Redirected to Google login
2. **User authorizes** → Google sends user data back to app
3. **App creates/updates user** → User logged in automatically
4. **Profile incomplete?** → Redirect to profile completion page
5. **Profile complete!** → Full access to swap features

---

## 🔒 Security Features

- ✅ Password nullable for Google OAuth users
- ✅ CSRF protection via Socialite
- ✅ Profile completion required before swapping
- ✅ Welcome bonus: 100 Cloin for new users

---

## 🐛 Troubleshooting

### Error: "redirect_uri_mismatch"
- Make sure the redirect URI in Google Cloud Console matches exactly with `GOOGLE_REDIRECT_URL` in `.env`
- Check for trailing slashes

### Error: "Client is unauthorized"
- Add your email as a test user in Google Cloud Console
- Make sure Google+ API is enabled

### Can't see Google button
- Clear browser cache
- Run `php artisan config:clear`
- Check if routes are registered: `php artisan route:list | grep google`

---

## 📝 For More Details

See [walkthrough.md](file:///C:/Users/oohli/.gemini/antigravity/brain/a09dce91-57a9-4720-b4ef-e4f1b7b8b61f/walkthrough.md) for complete documentation.
