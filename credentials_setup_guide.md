# API Credentials Configuration Guide

This file explains how to set up all the credentials you'll need in n8n for the social media automation workflow.

## Required Credentials in n8n

### 1. Google Gemini API

**Credential Type:** API Key (HTTP Header Auth)

**Setup:**
1. Go to: https://makersuite.google.com/app/apikey
2. Click "Create API Key"
3. Copy the API key

**n8n Configuration:**
- Credential Name: `Gemini API`
- Type: `Header Auth`
- Name: `x-goog-api-key`
- Value: `YOUR_GEMINI_API_KEY`

**Or use Query Auth:**
- Type: `Query Auth`
- Name: `key`
- Value: `YOUR_GEMINI_API_KEY`

---

### 2. Hugging Face API

**Credential Type:** API Key (HTTP Header Auth)

**Setup:**
1. Sign up at: https://huggingface.co/
2. Go to Settings → Access Tokens
3. Create new token with "read" permission

**n8n Configuration:**
- Credential Name: `Hugging Face API`
- Type: `Header Auth`
- Name: `Authorization`
- Value: `Bearer YOUR_HUGGINGFACE_TOKEN`

**Free Tier Limits:**
- Unlimited inference requests
- May have rate limiting during high traffic
- Models load on-demand (first request may be slow)

---

### 3. Instagram (via Facebook Graph API)

**Credential Type:** OAuth2 or Access Token

**Setup (Access Token Method - Easier for Testing):**
1. Go to: https://developers.facebook.com/
2. Create an App → Business Type
3. Add Instagram Basic Display or Instagram Graph API
4. Get Page Access Token from Graph API Explorer
5. Link Instagram Business Account to Facebook Page

**Get Instagram Account ID:**
```bash
curl "https://graph.facebook.com/v18.0/me/accounts?access_token=YOUR_PAGE_ACCESS_TOKEN"
# Get page_id from response

curl "https://graph.facebook.com/v18.0/{page_id}?fields=instagram_business_account&access_token=YOUR_PAGE_ACCESS_TOKEN"
# Get instagram_business_account.id
```

**n8n Configuration:**
- Credential Name: `Facebook/Instagram API`
- Type: `Generic Credential Type` → `OAuth2 API`
- Or use custom fields:
  - `facebookAccessToken`: Your page access token
  - `instagramAccountId`: Your Instagram business account ID
  - `facebookPageId`: Your Facebook page ID

**Requirements:**
- Instagram must be a Business or Creator account
- Must be linked to a Facebook Page
- App must be approved for Instagram permissions

---

### 4. LinkedIn API

**Credential Type:** OAuth2

**Setup:**
1. Go to: https://www.linkedin.com/developers/
2. Create an App
3. Add Products: "Share on LinkedIn" and "Sign In with LinkedIn"
4. Get Client ID and Client Secret
5. Add Redirect URL: `https://your-n8n-instance.com/rest/oauth2-credential/callback`
6. Request API access (may need company verification)

**Get Person ID:**
```bash
curl -X GET 'https://api.linkedin.com/v2/me' \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
# Use 'id' from response
```

**n8n Configuration:**
- Credential Name: `LinkedIn OAuth2`
- Type: `OAuth2 API`
- Grant Type: `Authorization Code`
- Authorization URL: `https://www.linkedin.com/oauth/v2/authorization`
- Access Token URL: `https://www.linkedin.com/oauth/v2/accessToken`
- Client ID: `YOUR_CLIENT_ID`
- Client Secret: `YOUR_CLIENT_SECRET`
- Scope: `w_member_social r_liteprofile`
- Auth URI Query Parameters: Add `response_type: code`
- Custom field:
  - `linkedinPersonId`: Your LinkedIn person URN ID

---

### 5. TikTok API

**Credential Type:** OAuth2

**Setup:**
1. Go to: https://developers.tiktok.com/
2. Create an App
3. Add "Content Posting API" capability
4. Get Client Key and Client Secret
5. Request production access (requires app review)

**n8n Configuration:**
- Credential Name: `TikTok OAuth2`
- Type: `OAuth2 API`
- Grant Type: `Authorization Code`
- Authorization URL: `https://www.tiktok.com/v2/auth/authorize/`
- Access Token URL: `https://open.tiktokapis.com/v2/oauth/token/`
- Client ID: `YOUR_CLIENT_KEY`
- Client Secret: `YOUR_CLIENT_SECRET`
- Scope: `video.upload,video.publish`

**Note:** TikTok API access requires app approval and is limited to business accounts.

---

### 6. Twitter/X API

**Credential Type:** OAuth 2.0

**Setup:**
1. Go to: https://developer.twitter.com/
2. Create a Project and App
3. Enable OAuth 2.0
4. Get API Key, API Secret, Bearer Token
5. Set up OAuth 2.0 redirect URLs

**n8n Configuration:**
- Credential Name: `Twitter OAuth2`
- Type: `OAuth2 API`
- Grant Type: `Authorization Code`
- Authorization URL: `https://twitter.com/i/oauth2/authorize`
- Access Token URL: `https://api.twitter.com/2/oauth2/token`
- Client ID: `YOUR_CLIENT_ID`
- Client Secret: `YOUR_CLIENT_SECRET`
- Scope: `tweet.read tweet.write users.read offline.access`

**Alternative (API v1.1 with media):**
- Use Twitter API v1.1 for media upload
- Requires OAuth 1.0a
- More complex but supports image uploads

---

### 7. Google Sheets (for Analytics)

**Credential Type:** Google OAuth2 or Service Account

**Setup (OAuth2 - Recommended):**
1. Go to: https://console.cloud.google.com/
2. Create a project
3. Enable Google Sheets API
4. Create OAuth 2.0 credentials
5. Add redirect URI: `https://your-n8n-instance.com/rest/oauth2-credential/callback`

**n8n Configuration:**
- Credential Name: `Google Sheets OAuth2`
- Type: `Google OAuth2 API`
- Or use built-in `Google Sheets` credential type
- Scope: `https://www.googleapis.com/auth/spreadsheets`

**Create Analytics Sheet:**
Create a Google Sheet with these columns:
- contentId
- timestamp
- category
- companyName
- productName
- platforms
- instagramPostId
- linkedinPostId
- tiktokPostId
- facebookPostId
- twitterPostId
- status
- impressions (manual tracking)
- engagement (manual tracking)

---

## Alternative: Using Buffer (Easier Setup)

If social media APIs are too complex, use Buffer's free tier:

**Buffer API Setup:**
1. Sign up at: https://buffer.com/
2. Connect your social accounts (Instagram, LinkedIn, Facebook, Twitter)
3. Get API access token from https://buffer.com/developers/api
4. Free tier: 10 scheduled posts

**n8n Configuration:**
- Credential Name: `Buffer API`
- Type: `Header Auth`
- Name: `Authorization`
- Value: `Bearer YOUR_BUFFER_ACCESS_TOKEN`

**API Endpoint:**
```
POST https://api.bufferapp.com/1/updates/create.json
```

**Supported Platforms:**
- Facebook Pages
- Twitter
- LinkedIn Pages
- Instagram Business (limited)

---

## Credential Storage in n8n

### Method 1: Via n8n UI
1. Go to Settings → Credentials
2. Click "Add Credential"
3. Search for credential type
4. Fill in details
5. Test connection
6. Save

### Method 2: Via Environment Variables
Add to `.env` file:
```bash
# Gemini
GEMINI_API_KEY=your_key_here

# Hugging Face
HUGGINGFACE_API_KEY=your_token_here

# Facebook/Instagram
FACEBOOK_ACCESS_TOKEN=your_token_here
INSTAGRAM_ACCOUNT_ID=your_id_here
FACEBOOK_PAGE_ID=your_page_id_here

# LinkedIn
LINKEDIN_CLIENT_ID=your_client_id
LINKEDIN_CLIENT_SECRET=your_secret
LINKEDIN_PERSON_ID=your_person_id

# TikTok
TIKTOK_CLIENT_KEY=your_key
TIKTOK_CLIENT_SECRET=your_secret

# Twitter
TWITTER_API_KEY=your_key
TWITTER_API_SECRET=your_secret
TWITTER_BEARER_TOKEN=your_token

# Google Sheets
GOOGLE_SHEETS_CLIENT_ID=your_id
GOOGLE_SHEETS_CLIENT_SECRET=your_secret
```

---

## Testing Credentials

### Test Gemini:
```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"contents":[{"parts":[{"text":"Say hello"}]}]}'
```

### Test Hugging Face:
```bash
curl https://api-inference.huggingface.co/models/stabilityai/stable-diffusion-xl-base-1.0 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"inputs":"a cat"}'
```

### Test Instagram:
```bash
curl "https://graph.facebook.com/v18.0/me/accounts?access_token=YOUR_TOKEN"
```

### Test LinkedIn:
```bash
curl -X GET 'https://api.linkedin.com/v2/me' \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

---

## Free Tier Limitations Summary

| Service | Free Tier Limit | Best For |
|---------|----------------|----------|
| Gemini | 60 req/min | Prompt generation |
| Hugging Face | Unlimited* | Image generation |
| Instagram API | Free (with business account) | Social posting |
| LinkedIn API | Free (with approved app) | B2B marketing |
| TikTok API | Limited (needs approval) | Video content |
| Twitter API | Free tier available | Micro-content |
| Buffer | 10 posts/month | Testing workflow |
| Google Sheets | Free | Analytics tracking |

*Rate limited during high traffic

---

## Security Best Practices

1. **Never commit credentials to Git**
2. **Use environment variables** for sensitive data
3. **Rotate tokens regularly** (every 90 days)
4. **Use OAuth2 when possible** (more secure than API keys)
5. **Set up webhook URLs** with HTTPS only
6. **Limit API scopes** to minimum required
7. **Monitor API usage** to detect unauthorized access
8. **Enable 2FA** on all developer accounts

---

## Troubleshooting

### Issue: "Invalid Access Token"
- **Solution:** Regenerate token, ensure correct scope permissions

### Issue: "Rate Limit Exceeded"
- **Solution:** Add delay nodes between requests, upgrade to paid tier

### Issue: "CORS Error"
- **Solution:** Use n8n's proxy feature, check allowed origins

### Issue: "Instagram: Cannot post image"
- **Solution:** Ensure Instagram is a Business account, check image format (JPEG/PNG), size (<8MB)

### Issue: "LinkedIn: Media upload failed"
- **Solution:** Use multi-part upload for large images, check media URN

### Issue: "TikTok: Production access required"
- **Solution:** Apply for production access or use test mode

---

## Next Steps

1. ✅ Get Gemini API key (5 minutes)
2. ✅ Get Hugging Face token (2 minutes)
3. ✅ Set up Facebook Developer account (30 minutes)
4. ✅ Link Instagram Business account (15 minutes)
5. ⏳ Apply for LinkedIn API access (1-2 weeks)
6. ⏳ Apply for TikTok API access (2-4 weeks)
7. ✅ Create Google Sheet for analytics (5 minutes)

**Quick Start Option:**
- Use Gemini + Hugging Face + Buffer
- This gets you up and running in under 30 minutes
- Supports Instagram, LinkedIn, Facebook, Twitter
- Upgrade to direct APIs later

---

## Support Resources

- **n8n Docs:** https://docs.n8n.io/
- **Gemini API:** https://ai.google.dev/docs
- **Hugging Face:** https://huggingface.co/docs
- **Meta for Developers:** https://developers.facebook.com/docs
- **LinkedIn Developers:** https://docs.microsoft.com/en-us/linkedin/
- **TikTok Developers:** https://developers.tiktok.com/doc
- **Twitter API:** https://developer.twitter.com/en/docs

---

**Last Updated:** February 2024
**Workflow Version:** 1.0
