# 🎬 Rasel TV - IPTV Streaming Platform

A modern, feature-rich IPTV player built with **Cloudflare Workers** that supports M3U playlists!

## ✨ Features

- 📺 **M3U Playlist Support** - Add any M3U playlist URL
- 🎥 **Video Player** - Built-in HTML5 video player with HLS/DASH support
- 📢 **Channel Grouping** - Automatically organizes channels by groups
- 🖼️ **Channel Logos** - Display channel thumbnails from playlist metadata
- 🔍 **Easy Navigation** - Sidebar with channel groups for quick access
- 💻 **Responsive Design** - Works on desktop, tablet, and mobile
- ⚡ **Fast & Lightweight** - Runs on Cloudflare Workers

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ installed
- Cloudflare account with Workers enabled
- Wrangler CLI installed

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/nikijasa440-gif/rasel-tv.git
   cd rasel-tv
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Cloudflare**
   - Edit `wrangler.toml` and add your Cloudflare credentials:
     ```toml
     account_id = "your-account-id"
     ```
   - Get your Account ID from [Cloudflare Dashboard](https://dash.cloudflare.com/)

4. **Run locally**
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:8787`

5. **Deploy to Cloudflare Workers**
   ```bash
   npm run deploy
   ```

## 📖 How to Use

1. **Open the app** in your browser
2. **Paste your M3U playlist URL** in the input field
3. **Click "Load Playlist"** to fetch channels
4. **Select a group** from the sidebar
5. **Click a channel** to start streaming
6. **Enjoy!** 🎉

## 📋 M3U Format

The app supports standard M3U format:

```
#EXTM3U
#EXTINF:-1 tvg-id="channel.id" tvg-name="Channel Name" tvg-logo="http://logo.url" group-title="Group Name",Channel Name
http://stream-url.m3u8
```

## 🔗 Example M3U Playlists

You can test with these public playlists:
- `https://example.com/playlist.m3u` (replace with your M3U URL)

## 🛠️ API Endpoints

### POST `/api/parse-m3u`
Parse an M3U playlist from URL

**Request:**
```json
{
  "url": "https://example.com/playlist.m3u"
}
```

**Response:**
```json
{
  "channels": [
    {
      "name": "Channel Name",
      "url": "http://stream-url.m3u8",
      "logo": "http://logo-url.png",
      "group": "Group Name"
    }
  ]
}
```

## 📱 Features Breakdown

### Channel Parsing
- Automatically extracts channel information from M3U files
- Supports `tvg-name`, `tvg-logo`, and `group-title` attributes
- Handles various stream formats (HLS, DASH, HTTP)

### Streaming Support
- **HLS (.m3u8)** - Using HLS.js
- **DASH (.mpd)** - Using DASH.js
- **HTTP Streams** - Raw video streams
- **Auto-detection** - Automatically selects appropriate player

### UI/UX
- Modern gradient design with smooth animations
- Channel search by group
- Quick channel switching
- Error handling and user feedback

## 🎨 Customization

### Change Colors
Edit the gradient colors in `src/index.js`:
```css
background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
```

### Modify Player Size
Change the video player dimensions:
```css
.video-player {
  width: 100%;
  height: 400px; /* Change this */
}
```

## 📦 Deployment

### Deploy to Cloudflare Workers

```bash
# Make sure you're logged in
wrangler login

# Deploy
npm run deploy
```

Your app will be available at: `https://rasel-tv.<your-account>.workers.dev`

## 🔒 Privacy & Security

- No data is stored or logged
- All stream URLs are handled client-side
- M3U playlists are processed on-demand
- CORS headers are properly configured

## ⚙️ Technical Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Cloudflare Workers (Node.js compatible)
- **Video Players**: HLS.js, DASH.js
- **Deployment**: Cloudflare Workers

## 📝 License

MIT License - feel free to use and modify!

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📞 Support

Having issues? Here are some tips:

- **Playlist won't load**: Ensure the URL is accessible and in M3U format
- **Stream won't play**: Check if the stream URL is still active
- **CORS errors**: The server might have CORS restrictions

## 🎯 Roadmap

- [ ] User authentication
- [ ] Playlist saving to database
- [ ] EPG (Electronic Program Guide)
- [ ] DVR/Recording capability
- [ ] Multi-language support
- [ ] Dark/Light theme toggle

---

**Made with ❤️ by Rasel TV**
