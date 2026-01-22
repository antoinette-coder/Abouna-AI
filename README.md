# Fr. Paul's Coptic Assistant - Netlify Deployment Guide

## 🎯 Quick Deploy to Netlify (5 Minutes)

### **Option 1: Deploy via Netlify Website (Easiest)**

1. **Prepare Your Files:**
   - Download the entire `coptic-assistant-app` folder
   - Make sure all files are present

2. **Go to Netlify:**
   - Visit https://app.netlify.com/
   - Sign up or log in (free account works!)

3. **Deploy:**
   - Click **"Add new site"** → **"Deploy manually"**
   - **Drag and drop** the entire `coptic-assistant-app` folder
   - Netlify will automatically build and deploy!

4. **Done!**
   - You'll get a URL like: `https://fr-pauls-assistant-abc123.netlify.app`
   - The app is now live and accessible to Fr. Paul!

---

### **Option 2: Deploy via Netlify CLI**

```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Navigate to the project
cd coptic-assistant-app

# 3. Install dependencies
npm install

# 4. Build the app
npm run build

# 5. Deploy to Netlify
netlify deploy --prod
```

---

## 🔧 Configuration

### **API Key (Optional - for AI Chat)**

The AI chat features require an Anthropic API key. **The app works fine without it** - all sermons, books, search, and counseling content are fully accessible.

**To enable AI chat:**

1. Get API key from https://console.anthropic.com/
2. In Netlify dashboard:
   - Go to **Site settings** → **Environment variables**
   - Add: `REACT_APP_ANTHROPIC_API_KEY` = `your_key_here`
3. **Redeploy** the site

**Important:** API keys in frontend apps can be seen by users. For production use, consider setting up a backend proxy.

---

## 📦 What's Included

### **Content:**
- ✅ 190 Sermons (31 general + 159 Matthew series)
- ✅ 29 Books (9 PDFs + 20 AI references)
- ✅ Full Church Fathers library
- ✅ Bishop Youssef's marriage counseling resources

### **Features:**
- ✅ Sermon Library with search
- ✅ Books & Writings library
- ✅ Counseling resources (MFT-informed)
- ✅ Search across all content
- ✅ Beautiful Coptic Orthodox design
- ✅ AI Chat (requires API key)

---

## 🎨 Customization

### **Change Colors:**
Edit `src/App.js` and find:
- Gold: `#D4AF37`
- Burgundy: `#a50021`
- Background: `#F5E6D3`

### **Add More Sermons:**
In `src/App.js`, find the `sermons` array and add:
```javascript
{
  id: 191,
  title: "Your Sermon Title",
  date: "2025",
  topic: "Topic",
  verses: ["Matthew 5:1"],
  excerpt: "Brief description...",
  content: `Full sermon content...`
}
```

### **Add More Books:**
In `src/App.js`, find the `books` array and add similar entries.

---

## 🔄 Updating the Site

**To make changes:**

1. Edit files locally
2. Run `npm run build`
3. Deploy to Netlify again:
   - Drag & drop the `build` folder to Netlify
   - Or use CLI: `netlify deploy --prod`

**Netlify will update the live site automatically!**

---

## 📱 Making it App-Like

### **Add to Home Screen (iOS/Android):**

1. **Open the site** in mobile browser
2. **iOS**: Tap share icon → "Add to Home Screen"
3. **Android**: Menu → "Add to Home Screen" or "Install App"

The icon will appear on the home screen like a native app!

### **Custom Domain (Optional):**

1. In Netlify dashboard → **Domain settings**
2. Add your custom domain (e.g., `assistant.frpaul.org`)
3. Follow Netlify's DNS configuration steps

---

## 🆘 Troubleshooting

### **Build Fails:**
- Make sure all files are present
- Check that `package.json` has all dependencies
- Try: `npm install` then `npm run build` locally first

### **AI Chat Not Working:**
- Check if API key is set in Netlify environment variables
- Verify the key is valid at https://console.anthropic.com/
- Remember: API calls are limited by your Anthropic plan

### **Content Not Showing:**
- Check browser console for errors (F12)
- Verify all data arrays are properly formatted in `App.js`

---

## 📞 Support

For issues or questions about deployment, feel free to reach out!

The app is now ready to serve Fr. Paul and the Coptic Orthodox community! 🎁

---

## 🙏 Credits

Built with love for Fr. Paul Baky Mikhail and the Coptic Orthodox Church.

**Tech Stack:**
- React 18
- Tailwind CSS (via CDN)
- Lucide React Icons
- Anthropic Claude API (optional)

Glory to God forever. Amen. ☦️
