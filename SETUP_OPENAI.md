# 🤖 OpenAI API Setup Guide

## Quick Setup Steps

### 1. Get Your API Key
1. Visit [platform.openai.com](https://platform.openai.com)
2. Sign up or log in
3. Go to [API Keys](https://platform.openai.com/api-keys)
4. Click "Create new secret key"
5. Copy the key (starts with `sk-...`)

### 2. Add to Your Project
1. Open `server/.env` file
2. Replace this line:
   ```
   OPENAI_API_KEY=sk-your-openai-api-key-here
   ```
   With your actual key:
   ```
   OPENAI_API_KEY=sk-proj-your-actual-key-here
   ```

### 3. Restart Server
```bash
npm run dev
```

## 💰 Pricing & Usage

### Cost Breakdown
- **GPT-3.5-turbo**: ~$0.002 per chat message
- **New accounts**: $5 free credit
- **Typical usage**: $5-20/month for moderate use

### Usage Monitoring
- Check usage at [platform.openai.com/usage](https://platform.openai.com/usage)
- Set spending limits in billing settings
- Monitor token usage in real-time

## 🎯 What You Get With API Key

### Enhanced Chatbot
- **Personalized responses** based on user context
- **Natural conversations** about sustainability
- **Context awareness** of previous messages
- **Smart recommendations** based on carbon footprint

### Personalized Tips
- **Custom advice** based on user's actual footprint data
- **Specific recommendations** for highest impact areas
- **Actionable steps** tailored to user's lifestyle
- **Progress tracking** with AI insights

## 🔒 Security Best Practices

### Protect Your API Key
- ✅ Keep in `.env` file (never commit to git)
- ✅ Use environment variables in production
- ✅ Set usage limits to prevent unexpected charges
- ✅ Regenerate key if compromised

### Rate Limiting
- The app includes built-in rate limiting
- Maximum 100 requests per 15 minutes per IP
- Prevents API abuse and unexpected costs

## 🚀 Testing Your Setup

### 1. Check Server Logs
Look for this message when starting:
```
🤖 AI Integration: Enabled
```

### 2. Test Chatbot
- Open the chat widget
- Send a message like "Hello"
- Should get personalized AI response

### 3. Test Personalized Tips
- Complete carbon footprint calculation
- Check if tips are more specific and detailed

## 🆘 Troubleshooting

### Common Issues

**"AI Integration: Disabled"**
- Check if API key is correctly set in `.env`
- Ensure key starts with `sk-`
- Restart the server

**"OpenAI API error"**
- Check your billing setup
- Verify you have remaining credits
- Check API key permissions

**Fallback Responses**
- App automatically uses fallback responses if API fails
- No functionality is lost without API key
- Upgrade to get enhanced AI features

## 📞 Support

If you need help:
1. Check [OpenAI Documentation](https://platform.openai.com/docs)
2. Visit [OpenAI Help Center](https://help.openai.com)
3. Check your API usage and billing status

---

**Note**: The app works perfectly without an API key using smart fallback responses. The OpenAI integration adds enhanced personalization and natural conversation capabilities.