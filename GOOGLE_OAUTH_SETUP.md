# Google OAuth Setup Instructions

To fix the Google OAuth login issue, you need to set up real Google OAuth credentials:

## Step 1: Create Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Navigate to "APIs & Services" > "Credentials"
4. Click "Create Credentials" > "OAuth client ID"
5. Choose "Web application" as the application type
6. Set the following authorized redirect URIs:
   - `http://localhost:3000/api/auth/callback/google`
   - `https://unflapping-hye-supervigilantly.ngrok-free.dev/api/auth/callback/google`
   - `http://192.168.0.199:3000/api/auth/callback/google` (if needed for network access)

## Step 2: Update .env File

Replace the test credentials in your `.env` file with your actual Google OAuth credentials:

```env
GOOGLE_CLIENT_ID="your-actual-google-client-id.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="your-actual-google-client-secret"
```

## Step 3: Configure Authorized Domains

In the Google Cloud Console, also add these authorized JavaScript origins:
- `http://localhost:3000`
- `http://192.168.0.199:3000` (if needed)

## Alternative: Use Email/Password Authentication

If you don't want to set up Google OAuth right now, you can use the email/password registration system that's already built into the application. Users can sign up with their email and password instead of using Google OAuth.

## Testing

After updating the credentials, restart your development server:
```bash
npm run dev
```

The Google OAuth login should now work properly.