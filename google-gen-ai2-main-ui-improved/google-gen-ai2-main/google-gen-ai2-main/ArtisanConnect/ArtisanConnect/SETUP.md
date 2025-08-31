# ArtisanConnect Setup Guide

## Overview

ArtisanConnect is a platform that helps artisans create and manage their product listings with AI assistance. This guide will help you set up the application with MongoDB database and Gemini AI integration.

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or cloud)
- Gemini API key (optional, for AI features)

## Environment Variables

Copy `env.example` to `.env` and configure the following variables:

### Required for MongoDB
```bash
MONGODB_URL=mongodb://localhost:27017/artisanconnect
```

### Required for AI Features
```bash
GEMINI_API_KEY=your_gemini_api_key_here
```

### Optional
```bash
PORT=5000
NODE_ENV=development
SECRET_KEY=your-secret-key-change-in-production
```

## Database Setup

### Option 1: Local MongoDB

1. **Install MongoDB locally:**
   - Windows: Download from [MongoDB website](https://www.mongodb.com/try/download/community)
   - macOS: `brew install mongodb-community`
   - Linux: `sudo apt install mongodb`

2. **Start MongoDB service:**
   ```bash
   # Windows
   net start MongoDB
   
   # macOS/Linux
   sudo systemctl start mongod
   ```

3. **Verify connection:**
   ```bash
   mongosh
   ```

### Option 2: MongoDB Atlas (Cloud)

1. **Create MongoDB Atlas account:**
   - Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
   - Create a free cluster

2. **Get connection string:**
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string

3. **Update environment variable:**
   ```bash
   MONGODB_URL=mongodb+srv://username:password@cluster.mongodb.net/artisanconnect
   ```

## AI Setup (Gemini API)

### Get Gemini API Key

1. **Visit Google AI Studio:**
   - Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with your Google account

2. **Create API Key:**
   - Click "Create API Key"
   - Copy the generated key

3. **Set environment variable:**
   ```bash
   GEMINI_API_KEY=your_actual_api_key_here
   ```

### AI Features Available

With Gemini API enabled, you get:
- **Product Analysis**: AI analyzes product descriptions and generates enhanced titles, descriptions, and keywords
- **AI Assistant Chat**: Get AI-powered suggestions for improving product listings
- **Image Description Generation**: Generate detailed descriptions for product images
- **Smart Pricing**: AI suggests appropriate pricing based on product details

## Installation & Running

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment:**
   ```bash
   cp env.example .env
   # Edit .env with your configuration
   ```

3. **Start the application:**
   ```bash
   npm run dev
   ```

4. **Access the application:**
   - Frontend: http://localhost:5000
   - API: http://localhost:5000/api

## Database Schema

The application creates the following collections in MongoDB:

### Users
- `email` (unique)
- `name`
- `avatar`
- `createdAt`
- `updatedAt`

### Products
- `userId`
- `title`
- `description`
- `keywords` (array)
- `price` (in cents)
- `category`
- `originalContent`
- `aiGenerated` (boolean)
- `published` (boolean)
- `publishedTo` (array)
- `mediaUrls` (array)
- `createdAt`
- `updatedAt`

### Contacts
- `name`
- `email`
- `message`
- `createdAt`

### Sessions
- `sessionId` (unique)
- `userId`
- `data`
- `createdAt`
- `expiresAt`

## Troubleshooting

### MongoDB Connection Issues

1. **Check if MongoDB is running:**
   ```bash
   # Windows
   net start MongoDB
   
   # macOS/Linux
   sudo systemctl status mongod
   ```

2. **Verify connection string:**
   - Ensure `MONGODB_URL` is correctly formatted
   - Check username/password if using Atlas

3. **Check firewall settings:**
   - Ensure port 27017 is open for local MongoDB
   - For Atlas, ensure your IP is whitelisted

### Gemini API Issues

1. **Check API key:**
   - Verify `GEMINI_API_KEY` is set correctly
   - Ensure the key is valid and has proper permissions

2. **API limits:**
   - Free tier has rate limits
   - Check [Google AI Studio quotas](https://makersuite.google.com/app/apikey)

3. **Fallback behavior:**
   - If Gemini API fails, the app uses custom AI logic
   - Check console logs for specific error messages

## Production Deployment

### Environment Variables for Production

```bash
NODE_ENV=production
MONGODB_URL=mongodb+srv://username:password@cluster.mongodb.net/artisanconnect
GEMINI_API_KEY=your_production_api_key
SECRET_KEY=your_secure_secret_key
PORT=5000
```

### Security Considerations

1. **Database:**
   - Use strong passwords for MongoDB
   - Enable network security (IP whitelisting)
   - Use SSL/TLS connections

2. **API Keys:**
   - Never commit API keys to version control
   - Use environment variables
   - Rotate keys regularly

3. **Application:**
   - Use HTTPS in production
   - Set secure session cookies
   - Implement rate limiting

## Support

For issues or questions:
1. Check the console logs for error messages
2. Verify all environment variables are set correctly
3. Ensure MongoDB and Gemini API are accessible
4. Check the troubleshooting section above
