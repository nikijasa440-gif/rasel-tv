# 🚀 Rasel TV - Setup Guide

## Step-by-Step Setup

### 1️⃣ Prerequisites
- Node.js 16+ ([Download](https://nodejs.org/))
- Cloudflare account ([Sign up](https://dash.cloudflare.com/sign-up))
- Git installed

### 2️⃣ Install Wrangler CLI

```bash
npm install -g wrangler
```

Or use npm locally:
```bash
npm install wrangler --save-dev
```

### 3️⃣ Clone & Setup Repository

```bash
git clone https://github.com/nikijasa440-gif/rasel-tv.git
cd rasel-tv
npm install
```

### 4️⃣ Configure Cloudflare Account

1. Run: `wrangler login`
2. You'll be redirected to authorize Wrangler
3. Copy your **Account ID** from [Cloudflare Dashboard](https://dash.cloudflare.com/)
4. Edit `wrangler.toml`:
   ```toml
   account_id = "your-account-id-here"
   ```

### 5️⃣ Test Locally

```bash
npm run dev
```

Visit: `http://localhost:8787`

### 6️⃣ Deploy to Cloudflare Workers

```bash
npm run deploy
```

Your app will be live at: `https://rasel-tv.<account-id>.workers.dev`

## 📋 M3U Playlist Sources

**Where to find M3U playlists:**

1. **Public Playlists**
   - Search "M3U playlist" on GitHub
   - Look for IPTV communities

2. **Create Your Own**
   - Use any text editor
   - Format: Standard M3U with stream URLs

3. **Example Format**
   ```
   #EXTM3U
   #EXTINF:-1 tvg-id="1" tvg-name="Channel 1" tvg-logo="http://logo.png" group-title="Movies",Channel 1
   http://stream-url.m3u8
   ```

## ✅ Verification

After deployment, verify everything works:

1. ✅ App loads without errors
2. ✅ Can paste M3U URL
3. ✅ Channels load correctly
4. ✅ Video player works
5. ✅ Channel switching works

## 🆘 Troubleshooting

### Issue: "wrangler: command not found"
```bash
npm install -g wrangler
# OR
npx wrangler --version
```

### Issue: "account_id is required"
1. Get Account ID from [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Open `wrangler.toml`
3. Add your Account ID

### Issue: "Build failed"
```bash
rm -rf node_modules
npm install
npm run dev
```

### Issue: Playlist won't load
- Check if M3U URL is correct
- Ensure playlist is publicly accessible
- Try a different M3U playlist

### Issue: Video won't play
- Check if stream URL is active
- Try another channel
- Check browser console for errors

## 📚 Resources

- [Wrangler Documentation](https://developers.cloudflare.com/workers/wrangler/)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [HLS.js Documentation](https://github.com/video-dev/hls.js/)
- [DASH.js Documentation](https://dashif.org/reference/dash.js/)

## 💡 Tips

1. **Performance**: Cloudflare Workers are super fast for serving this app
2. **Scale**: Workers can handle thousands of concurrent users
3. **Cost**: Free tier includes 100,000 requests/day
4. **Custom Domain**: Add your own domain in Cloudflare settings

## 🎯 Next Steps

1. Deploy the app
2. Find or create an M3U playlist
3. Test with different streams
4. Share with friends!

---

Happy streaming! 🎬
