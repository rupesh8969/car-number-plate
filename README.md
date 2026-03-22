# 🚗 ANPR — Vehicular Identification System

A modern, intuitive web-based **Automatic Number Plate Recognition (ANPR)** system designed to identify and manage vehicle registration plates with an elegant, professional interface.

---

## 🎯 Live Demo

🚀 **Try it now:** https://car-number-plate1.vercel.app/

Experience the ANPR system in action! Upload vehicle images, enter plate numbers manually, or use the camera feature to identify vehicles in real-time.

---

## ✨ Features

### 🎯 Core Functionality
- **📸 Image Upload** - Upload vehicle images for license plate extraction
- **🔤 Plate Recognition** - Advanced OCR-based detection of license plate numbers
- **⌨️ Manual Input** - Manually enter plate numbers for vehicle identification
- **🔍 Search & Query** - Query vehicle details using recognized plate numbers
- **📊 History Tracking** - Keep a record of all scanned/searched plates
- **💾 Data Export** - Export recognition history for reporting and analysis

### 🎨 UI/UX Excellence
- **🌙 Dark Mode Interface** - Easy on the eyes with a professional dark theme
- **⚡ Real-time Updates** - Instant feedback and status indicators
- **📱 Responsive Design** - Works seamlessly on desktop and mobile devices
- **🎭 Modern Styling** - Beautiful gradient backgrounds and smooth animations
- **🔔 Live Status** - Real-time indicators showing system activity

### 🛡️ Advanced Features
- **🔐 Sample Plates** - Pre-loaded sample plates for quick testing
- **📋 Multi-tab Interface** - Organized sections for different operations
- **🎚️ Performance Metrics** - Display processing speed and accuracy stats
- **✅ Validation** - Input validation and format checking
- **🌐 RESTful Integration** - Ready for backend API integration

---

## 🏗️ Technical Stack

### Frontend Technologies
- **HTML5** - Semantic markup and structure
- **CSS3** - Advanced styling with CSS variables and animations
- **JavaScript** - Dynamic interactions and image processing
- **Modern Web APIs** - File API, Canvas API, Fetch API

### Design & UX
- **Custom CSS Variables** - Flexible theming system
- **Smooth Animations** - Keyframe animations for visual feedback
- **Grid Layout** - Responsive two-panel layout
- **Typography** - Google Fonts (Space Mono, DM Sans)

### Color Scheme
```
🎨 Primary: #3B82F6 (Blue)
✨ Accent: #06B6D4 (Cyan)
✅ Success: #10B981 (Green)
❌ Error: #EF4444 (Red)
⚠️ Warning: #F59E0B (Amber)
🏆 Premium: #FFD700 (Gold)
🌑 Background: #0A0E1A (Dark Navy)
```

---

## 📁 Project Structure

```
car-number-plate/
├── 📄 index.html          # Main application file
├── 📖 README.md           # Project documentation
└── 🎯 assets/             # (Optional) Images and icons
```

---

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for Google Fonts)

### Installation & Usage

1. **Clone the Repository**
   ```bash
   git clone https://github.com/rupesh8969/car-number-plate.git
   cd car-number-plate
   ```

2. **Open in Browser**
   - Double-click `index.html` to open in default browser
   - Or right-click → "Open with" → Choose your browser

3. **Start Using**
   - Upload images using the upload zone
   - Enter plate numbers manually
   - View results and history in real-time

---

## 💡 Usage Guide

### 🖼️ Image Upload Tab
1. Click the upload zone or drag-and-drop an image
2. System analyzes the image
3. Detected plate number appears automatically
4. Review and confirm the result
5. Save to history

### ⌨️ Manual Entry Tab
1. Enter the plate number in the input field
2. System formats and validates the input
3. Click "Search" or "Add" to process
4. View associated vehicle information
5. Options to save or export

### 📊 History Tab
1. View all previously scanned/searched plates
2. Sort by date or plate number
3. View details for each entry
4. Export history as CSV/JSON
5. Clear history if needed

### ⚙️ Settings Tab
1. Configure recognition preferences
2. Adjust display options
3. Set notification preferences
4. Manage data storage
5. View system statistics

---

## 🎨 Customization

### Change Theme Colors
Edit the CSS variables in the `<style>` section:
```css
:root {
  --accent: #3b82f6;      /* Change primary color */
  --accent2: #06b6d4;     /* Change accent color */
  --green: #10b981;       /* Change success color */
  --bg: #0a0e1a;          /* Change background */
}
```

### Modify Layout
- Adjust `.container` grid for different panel widths
- Modify padding and margins in `.left-panel` and `.right-panel`
- Customize button styles in `.btn` and `.btn-*` classes

### Add New Features
The JavaScript functions are modular and can be extended:
- Add new API endpoints
- Integrate with real ANPR engines
- Add database connectivity
- Enhance image processing

---

## 🔧 Browser Compatibility

| Browser | Support |
|---------|---------|
| 🔵 Chrome | ✅ Full |
| 🦊 Firefox | ✅ Full |
| 🍎 Safari | ✅ Full |
| 🌐 Edge | ✅ Full |
| 📱 Mobile browsers | ✅ Responsive |

---

## 📝 API Integration (Ready for Enhancement)

The application is structured to easily integrate with:
- **ANPR Processing APIs** (Google Cloud Vision, AWS Rekognition, etc.)
- **Vehicle Database APIs** (MOA, RTO databases)
- **Image Processing Services** (Image enhancement, denoising)
- **Analytics Backends** (Data storage and reporting)

### Example Integration Points:
```javascript
// Ready for real API calls
const recognizePlate = async (imageData) => {
  const response = await fetch('/api/recognize', {
    method: 'POST',
    body: imageData
  });
  return await response.json();
};

// Connect to vehicle database
const getVehicleInfo = async (plateNo) => {
  const response = await fetch(`/api/vehicle/${plateNo}`);
  return await response.json();
};
```

---

## 🐛 Known Limitations & Future Improvements

### Current Limitations
- ⚠️ Frontend-only (suitable for demos and prototypes)
- ⚠️ Requires backend integration for real ANPR processing
- ⚠️ No persistent data storage (uses session/localStorage)

### 🎯 Future Roadmap
- [ ] 🤖 ML-based plate recognition engine
- [ ] 💾 Database integration for plate history
- [ ] 🔐 User authentication and roles
- [ ] 📊 Advanced analytics dashboard
- [ ] 🌍 Multi-language support
- [ ] 📱 Mobile app version
- [ ] 🎥 Real-time video feed processing
- [ ] 🔔 Notification system
- [ ] 📤 Export to PDF/Excel
- [ ] 🌙 Dark/Light mode toggle

---

## 📄 License

This project is open source and available under the MIT License.

---

## 👤 Author

**Rupesh** 
- GitHub: [@rupesh8969](https://github.com/rupesh8969)
- Repository: [car-number-plate](https://github.com/rupesh8969/car-number-plate)

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- 🐛 Report bugs
- ✨ Suggest features
- 🔧 Submit pull requests
- 📝 Improve documentation

### Steps to Contribute:
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📞 Support & Contact

For any questions or issues:
- 📧 Open an issue on GitHub
- 💬 Start a discussion
- 🔗 Check existing documentation

---

## 🙏 Acknowledgments

- 🎨 **Fonts**: Google Fonts (Space Mono, DM Sans)
- 💻 **Inspiration**: Modern ANPR systems and vehicle identification platforms
- 🌟 Thanks to all contributors and users!

---

**⭐ If you find this useful, please star the repository! ⭐**

### Made with ❤️ using HTML, CSS, and JavaScript
