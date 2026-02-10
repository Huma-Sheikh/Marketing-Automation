# Complete Setup & Connection Guide

This guide walks you through importing the JSON workflow and connecting all the pieces together.

## 🚀 Quick Start (30 Minutes)

### Prerequisites Checklist
- [ ] n8n installed (self-hosted or cloud)
- [ ] Google Gemini API key
- [ ] Hugging Face account & token
- [ ] At least one social media developer account

---

## STEP 1: Install n8n

### Option A: Self-Hosted (Recommended for Free)

**Using Docker (Easiest):**
```bash
# Create a directory for n8n
mkdir n8n-data
cd n8n-data

# Run n8n
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

**Using npm:**
```bash
npm install -g n8n
n8n start
```

**Access:** Open browser to `http://localhost:5678`

### Option B: n8n Cloud (Free Tier)
1. Go to https://n8n.io/
2. Sign up for free
3. Create new instance
4. Access your n8n instance URL

---

## STEP 2: Get API Keys (15 minutes)

### 2.1 Google Gemini API

1. Go to: https://makersuite.google.com/app/apikey
2. Click "Create API Key"
3. Select "Create API key in new project"
4. Copy the API key → Save it

**Test it:**
```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"contents":[{"parts":[{"text":"Hello"}]}]}'
```

### 2.2 Hugging Face Token

1. Sign up at: https://huggingface.co/
2. Go to Settings → Access Tokens
3. Click "New token"
4. Name: `n8n-social-automation`
5. Type: `Read`
6. Copy token → Save it

**Test it:**
```bash
curl https://api-inference.huggingface.co/models/gpt2 \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"inputs":"test"}'
```

---

## STEP 3: Import Workflow to n8n

### 3.1 Import the JSON File

1. Open n8n in browser
2. Click **"Workflows"** in sidebar
3. Click **"Add Workflow"** → **"Import from File"**
4. Select `complete_workflow.json`
5. Click **"Import"**

### 3.2 Workflow Will Show Errors (Normal!)
- Red exclamation marks on nodes
- "Credentials required" warnings
- This is expected - we'll fix it next

---

## STEP 4: Configure Credentials in n8n

### 4.1 Add Gemini Credentials

1. Click any **Gemini node** (red exclamation mark)
2. In the right panel, find **"Authentication"**
3. Click **"Create New Credential"**
4. Select **"Generic Credential Type"** → **"Query Auth"**
5. Fill in:
   - **Credential Name:** `Gemini API`
   - **Name:** `key`
   - **Value:** `YOUR_GEMINI_API_KEY`
6. Click **"Save"**
7. Click back to node, select the credential
8. Repeat for all Gemini nodes

**Alternative (Header Auth):**
- Type: `Header Auth`
- Name: `x-goog-api-key`
- Value: `YOUR_GEMINI_API_KEY`

### 4.2 Add Hugging Face Credentials

1. Click **"Hugging Face - Generate Image"** node
2. Click **"Create New Credential"**
3. Select **"Header Auth"**
4. Fill in:
   - **Credential Name:** `Hugging Face API`
   - **Name:** `Authorization`
   - **Value:** `Bearer YOUR_HUGGINGFACE_TOKEN`
5. Save and assign to node

### 4.3 Add Social Media Credentials

We'll start with just one platform to test, then add more later.

**For Instagram (via Facebook):**

1. Go to https://developers.facebook.com/
2. Create an App → **"Business"** type
3. Add **"Instagram Graph API"** product
4. Go to Tools → Graph API Explorer
5. Select your app
6. Click **"Generate Access Token"**
7. Permissions needed: `instagram_basic`, `instagram_content_publish`, `pages_read_engagement`
8. Copy the token

**Get Instagram Account ID:**
```bash
# First, get your page ID
curl "https://graph.facebook.com/v18.0/me/accounts?access_token=YOUR_TOKEN"

# Then get Instagram account linked to page
curl "https://graph.facebook.com/v18.0/{PAGE_ID}?fields=instagram_business_account&access_token=YOUR_TOKEN"
```

**In n8n:**
1. Click **"Post to Instagram"** node
2. Doesn't exist as pre-built? Use **HTTP Request** node
3. We'll use custom credentials
4. Add these in **Settings → Variables**:
   - `FACEBOOK_ACCESS_TOKEN`: Your access token
   - `INSTAGRAM_ACCOUNT_ID`: Your Instagram ID
   - `FACEBOOK_PAGE_ID`: Your Facebook page ID

### 4.4 Configure Google Sheets (Optional - for analytics)

1. Go to https://console.cloud.google.com/
2. Create new project
3. Enable **"Google Sheets API"**
4. Create **OAuth 2.0 credentials**
5. In n8n:
   - Click **"Log to Google Sheets"** node
   - Click credential dropdown
   - **"Create New Credential"**
   - Select **"Google Sheets OAuth2 API"**
   - Fill in Client ID and Secret
   - Click **"Connect my account"**
   - Authorize

6. Create Google Sheet:
   - Create new sheet named "Social Media Analytics"
   - Add columns: `contentId`, `timestamp`, `category`, `companyName`, `productName`, `platforms`, `instagramPostId`, `linkedinPostId`, `tiktokPostId`, `status`

7. Get Sheet ID from URL:
   `https://docs.google.com/spreadsheets/d/{SHEET_ID}/edit`

8. In n8n node, select your sheet

---

## STEP 5: Test the Workflow (Basic Test)

### 5.1 Activate Form Trigger

1. Click **"Form Trigger - User Input"** node
2. Look for **"Webhook URL"** at top
3. Should see something like: `https://your-n8n.com/form/social-media-form`
4. Click **"Test URL"** or copy it

### 5.2 Fill Out the Form

1. Open the form URL in browser
2. Fill in test data:
   - **Category:** Perfume
   - **Company Name:** Test Fragrance Co.
   - **Product Name:** Ocean Breeze
   - **Description:** A fresh, aquatic fragrance
   - **Target Audience:** Women 25-35
   - **Brand Colors:** #0066CC, #FFFFFF
   - **Mood:** Fresh & Clean
   - **Platforms:** Instagram (for testing)
   - **Variations:** 1

3. Click **"Generate Content"**

### 5.3 Monitor Workflow Execution

1. Go back to n8n
2. Click **"Executions"** in left sidebar
3. You should see a new execution running
4. Click on it to see progress
5. Watch as each node completes:
   - ✅ Form Trigger receives data
   - ✅ Gemini generates prompt
   - ✅ Hugging Face generates image
   - ✅ Gemini generates captions
   - ✅ Data merged and processed

### 5.4 Approve Content

1. Workflow will pause at **"Approval Form"** node
2. You'll receive an approval form URL (check execution details)
3. Open the URL
4. You should see:
   - Generated image
   - Image prompt used
   - Captions for all platforms
5. Select **"Approve & Post Now"**
6. Submit

### 5.5 Check Results

1. Workflow continues to posting
2. Check your Instagram account
3. Post should appear!
4. Check Google Sheet (if configured)
5. New row should be added with post details

---

## STEP 6: Understanding the Workflow Flow

### Visual Flow Diagram

```
USER FILLS FORM
    ↓
[1] Form Trigger - User Input
    ↓
[2] Set Input Data (stores all inputs)
    ↓
[3] Gemini - Generate Image Prompt
    ↓
[4] Extract Image Prompt (parses JSON response)
    ↓
[5] Hugging Face - Generate Image (creates image from prompt)
    ↓
    ├→ [6] Gemini - Generate Captions (parallel)
    ↓
[7] Merge Image & Captions
    ↓
[8] Process & Combine Data (JavaScript processing)
    ↓
[9] Approval Form (PAUSES - waits for user)
    ↓
[10] Check Approval Status
    ↓
    ├─ Approved → [11] Set Approved → [12] Split By Platform
    └─ Rejected → [13] Set Rejected → END
    ↓
[14] Route to Platform (Switch node)
    ↓
    ├→ [15] Post to Instagram
    ├→ [16] Post to LinkedIn
    ├→ [17] Post to TikTok
    ├→ [18] Post to Facebook
    └→ [19] Post to Twitter
    ↓
[20] Merge All Posts (combine results)
    ↓
[21] Log to Google Sheets (analytics)
    ↓
[22] Success Response (confirmation)
```

### Key Connection Points

**Connection 1-2:** Form data flows to Set node
- Expression: `{{ $json }}` passes all form data

**Connection 3-4:** Gemini response to parser
- Expression: `{{ $json.candidates[0].content.parts[0].text }}` extracts prompt

**Connection 5 & 6 → 7:** Parallel processing
- Image generation and caption generation happen simultaneously
- Merge node waits for both before continuing

**Connection 8-9:** Data preparation for approval
- JavaScript processes and formats everything
- Binary image data preserved

**Connection 10 → 11/13:** Conditional split
- IF approved → continue to posting
- IF rejected → end workflow

**Connection 14 → 15-19:** Platform routing
- Switch node sends to multiple outputs
- Each platform gets its own branch

**Connection 15-19 → 20:** Parallel posting
- All platforms post simultaneously
- Merge waits for all to complete

---

## STEP 7: Customizing the Workflow

### Modify Form Fields

**To add a new field:**
1. Click **"Form Trigger"** node
2. Click **"Add Field"**
3. Configure:
   - Label
   - Type (text, dropdown, number, etc.)
   - Required or optional
   - Default value

**Example: Add "Promotional Discount" field:**
```json
{
  "fieldLabel": "Discount Percentage (Optional)",
  "fieldType": "number",
  "requiredField": false,
  "placeholder": "10"
}
```

### Modify Gemini Prompts

**To change how images are generated:**
1. Click **"Gemini - Generate Image Prompt"** node
2. Find the `jsonBody` section
3. Modify the prompt text
4. Example: Add more emphasis on luxury

```javascript
"text": "You are an expert luxury brand creative director...
// Add specific instructions like:
- Use golden ratio composition
- Emphasize premium materials
- Include subtle texture details
- Ensure high-end aesthetic"
```

### Change Image Generation Settings

**To improve image quality:**
1. Click **"Hugging Face - Generate Image"** node
2. Modify `jsonBody`:

```javascript
{
  "inputs": "{{ $('Extract Image Prompt').item.json.imagePrompt }}",
  "parameters": {
    "negative_prompt": "low quality, blurry, amateur, grainy, pixelated, distorted, watermark, text",
    "num_inference_steps": 50,  // Increase to 75 for better quality
    "guidance_scale": 7.5,       // Increase to 9 for more prompt adherence
    "width": 1024,               // Change dimensions if needed
    "height": 1024
  }
}
```

### Disable Platforms You Don't Use

1. Click **"Route to Platform"** node (Switch node)
2. Find the platform you want to disable
3. Delete that output branch
4. Or change the condition to never match

**Example: Disable TikTok:**
- Simply delete the TikTok branch and node
- Or modify condition to `1 === 0` (always false)

---

## STEP 8: Adding More Platforms

### Template for Adding LinkedIn

1. **Get LinkedIn Credentials:**
   - Go to https://www.linkedin.com/developers/
   - Create an app
   - Get Client ID and Secret
   - Set redirect URL: `https://your-n8n.com/rest/oauth2-credential/callback`

2. **Add LinkedIn OAuth2 in n8n:**
   - Settings → Credentials
   - Add Credential → OAuth2 API
   - Authorization URL: `https://www.linkedin.com/oauth/v2/authorization`
   - Access Token URL: `https://www.linkedin.com/oauth/v2/accessToken`
   - Client ID: Your ID
   - Client Secret: Your secret
   - Scope: `w_member_social r_liteprofile`

3. **Get Person ID:**
```bash
curl -X GET 'https://api.linkedin.com/v2/me' \
  -H 'Authorization: Bearer YOUR_TOKEN'
```

4. **Add to Variables:**
   - `LINKEDIN_PERSON_ID`: Your person URN

5. **Enable in Workflow:**
   - The LinkedIn node is already there
   - Just add your credentials
   - Enable the platform in form

---

## STEP 9: Error Handling & Debugging

### Common Errors

**Error: "Credentials required"**
- **Solution:** Add credentials to the node
- Click node → Select credential from dropdown

**Error: "Hugging Face model loading"**
- **Solution:** Wait 20-30 seconds, retry
- Models load on-demand on first request

**Error: "Instagram: Invalid media"**
- **Solution:** Check image format (must be JPEG/PNG)
- Check size (<8MB)
- Ensure Instagram is Business account

**Error: "Gemini: Quota exceeded"**
- **Solution:** Wait 1 minute (60 requests/min limit)
- Upgrade to paid tier for more quota

**Error: "Form not loading"**
- **Solution:** Check workflow is active
- Verify webhook URL is correct
- Clear browser cache

### Debug Mode

1. Click any node
2. Click **"Execute Node"** button
3. See output data in right panel
4. Check for errors in output

### View Execution Logs

1. Executions → Select execution
2. Click each node to see:
   - Input data
   - Output data
   - Error messages (if any)
3. Use this to trace where issues occur

---

## STEP 10: Making Workflow Active

### Activate for Production

1. Click **"Inactive"** toggle at top
2. Should turn green: **"Active"**
3. Workflow now runs automatically
4. Form is live and ready to use

### Share Form with Team

1. Copy form URL
2. Share with content creators
3. They can submit requests anytime
4. You'll get approval notifications

### Set Up Error Notifications

**Add Error Trigger Workflow:**
1. Create new workflow
2. Add **"Error Trigger"** node
3. Add **"Send Email"** node
4. Configure to email you when errors occur

---

## STEP 11: Testing All Platforms

### Test Matrix

| Platform | Works | Issues | Notes |
|----------|-------|--------|-------|
| Instagram | ⬜ | | |
| LinkedIn | ⬜ | | |
| TikTok | ⬜ | | Requires video |
| Facebook | ⬜ | | |
| Twitter | ⬜ | | |

**Testing Process:**
1. Select ONE platform in form
2. Generate content
3. Approve
4. Check if post appears
5. Check post ID in Google Sheet
6. Mark checkbox in matrix above
7. Repeat for each platform

---

## STEP 12: Optimization & Best Practices

### Performance Optimization

**1. Add Delays Between API Calls:**
```javascript
// Add "Wait" node between nodes
// Duration: 1-2 seconds
// Prevents rate limiting
```

**2. Enable Workflow Execution History:**
- Settings → Workflow Settings
- Save Execution Progress: ON
- Helps with debugging

**3. Use Conditional Execution:**
```javascript
// Only run certain nodes if data exists
// Add IF nodes before expensive operations
```

### Cost Optimization

**1. Use Caching:**
```javascript
// Store frequently used prompts
// Reuse successful image prompts
// Don't regenerate if content is same
```

**2. Batch Operations:**
```javascript
// Generate multiple variations at once
// Post to multiple platforms simultaneously
// Reduces total API calls
```

### Security Best Practices

**1. Never Hardcode Credentials:**
- Always use credential system
- Use environment variables
- Rotate tokens every 90 days

**2. Limit Form Access:**
- Use authentication on form
- Whitelist IP addresses
- Add CAPTCHA for public forms

**3. Data Privacy:**
- Don't log sensitive data
- Clear old executions regularly
- Use HTTPS for all webhooks

---

## STEP 13: Backup & Version Control

### Export Workflow

1. Click **"..."** (three dots) on workflow
2. Select **"Export"**
3. Save JSON file locally
4. Store in Git repository
5. Create backups weekly

### Version Control

**Using Git:**
```bash
git init n8n-workflows
cd n8n-workflows
cp ~/n8n/workflows/*.json .
git add .
git commit -m "Initial workflow backup"
git push origin main
```

---

## STEP 14: Scaling Up

### When to Scale

- Processing >100 posts/day
- Multiple users submitting content
- Need faster execution

### Scaling Options

**1. Upgrade n8n Instance:**
- Increase server resources
- Use dedicated database
- Enable queue mode

**2. Use Webhook Queuing:**
```javascript
// Add Queue node after form
// Process requests in batches
// Prevents overwhelming APIs
```

**3. Split into Multiple Workflows:**
- Workflow 1: Content generation
- Workflow 2: Approval handling
- Workflow 3: Platform posting
- Workflow 4: Analytics tracking

---

## STEP 15: Monitoring & Maintenance

### Weekly Checklist

- [ ] Check error rate (<5%)
- [ ] Review execution time (should be <2 min)
- [ ] Check API quota usage
- [ ] Verify all platforms still working
- [ ] Review generated content quality
- [ ] Check analytics accuracy
- [ ] Backup workflow JSON

### Monthly Checklist

- [ ] Update credentials if needed
- [ ] Review and optimize prompts
- [ ] Analyze performance metrics
- [ ] Add new features
- [ ] Clean up old executions
- [ ] Review and adjust budget

---

## TROUBLESHOOTING GUIDE

### Issue: Workflow Stuck at Approval

**Symptoms:**
- Execution shows "Running" forever
- Approval form never appears

**Solutions:**
1. Check approval form webhook URL
2. Verify workflow is active
3. Check browser console for errors
4. Try accessing approval URL directly

### Issue: Images Not Generating

**Symptoms:**
- Timeout errors
- "Model loading" errors

**Solutions:**
1. Wait 30 seconds and retry
2. Use different Hugging Face model
3. Reduce image size
4. Check API token is valid

### Issue: Posts Not Appearing

**Symptoms:**
- No errors but post doesn't show on platform
- Post ID returned but can't find post

**Solutions:**
1. Verify account permissions
2. Check account is Business/Creator type
3. Verify access token hasn't expired
4. Check platform API status page

---

## NEXT STEPS

Now that your workflow is set up:

1. ✅ Test with sample product
2. ✅ Verify each platform posts correctly
3. ✅ Set up analytics tracking
4. ✅ Create content library
5. ➡️ Add enhanced features (see enhanced_features.md)
6. ➡️ Invite team members to use form
7. ➡️ Monitor and optimize

---

**Support Resources:**
- n8n Community: https://community.n8n.io/
- n8n Docs: https://docs.n8n.io/
- This workflow's GitHub: [link to your repo]

**Questions?**
- Check executions log first
- Review error messages
- Test each node individually
- Ask in n8n community forum

**Success Metrics:**
- Time saved: ~80% vs manual posting
- Consistency: 100% brand-compliant content
- Engagement: Track in analytics
- Cost: <$10/month for APIs

---

Good luck with your social media automation! 🚀
