# Local Network File Transfer

A simple, beautiful file transfer application that works on your local network (Wi-Fi). Similar to AirDrop or ShareDrop, this allows you to share files between devices connected to the same network.

## How It Works

**The Core Concept:**
1. **Local HTTP Server**: The application runs a web server on your local IP address (e.g., `192.168.1.100:3000`)
2. **Same Network Access**: Any device connected to the same Wi-Fi network can access this server
3. **File Upload/Download**: Users can upload files through a web interface, and others can download them

**Key Technologies:**
- **Node.js + Express**: Backend server handling file uploads/downloads
- **Multer**: Middleware for handling multipart/form-data (file uploads)
- **HTML/CSS/JavaScript**: Frontend interface accessible from any device's browser

## Installation

1. **Install Node.js** (if you haven't already)
   - Download from: https://nodejs.org/

2. **Install Dependencies**
   ```bash
   npm install
   ```

## Usage

1. **Start the Server**
   ```bash
   npm start
   ```

2. **Find Your Network URL**
   - The server will display your local IP address
   - Example: `http://192.168.1.100:3000`

3. **Access from Any Device**
   - Open a web browser on any device connected to the same Wi-Fi
   - Navigate to the network URL shown in the terminal
   - Upload or download files!

## Features

- ✅ Drag & drop file upload
- ✅ Multiple file upload support
- ✅ Real-time upload progress
- ✅ File download with original names
- ✅ File deletion
- ✅ Responsive design (works on mobile too!)
- ✅ Beautiful, modern UI

## Security Note

⚠️ **Important**: This application is designed for trusted local networks only. It has no authentication or encryption. Only use it on networks you trust (like your home Wi-Fi).

## How Similar Services Work

- **AirDrop (Apple)**: Uses Bluetooth and Wi-Fi Direct (peer-to-peer)
- **ShareDrop**: Uses WebRTC for peer-to-peer connections
- **This App**: Uses a simple HTTP server on the local network (easier to understand and implement)

## Customization

- **Change Port**: Edit `PORT` in `server.js`
- **File Size Limit**: Edit `fileSize` limit in `server.js` (currently 1GB)
- **Upload Directory**: Change `uploadsDir` in `server.js`

## Troubleshooting

**Can't access from other devices?**
- Make sure both devices are on the same Wi-Fi network
- Check Windows Firewall settings (allow Node.js through firewall)
- Try accessing via IP address instead of localhost

**Files not uploading?**
- Check available disk space
- Verify file size is under the limit (1GB)
- Check server console for errors

## License

MIT

# Transfer-Wifi
