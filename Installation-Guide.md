# Installation Guide

## Quick Setup (3 Steps)

### 1. Clone & Configure
```bash
git clone https://github.com/Nom-nom-hub/World-CSS.git
cd World-CSS
cp env.example .env
```

### 2. Add API Key
Edit `.env`:
```env
OPENWEATHER_API_KEY=your_api_key_here
```

### 3. Include Files
Add to your HTML:
```html
<link rel="stylesheet" href="assets/world.css">
<script src="assets/world-config.js"></script>
<script src="assets/world.js"></script>
```

## Test It
- Visit `demo/index.php` for interactive demo
- Visit `example.html` for basic example

## Troubleshooting
- Check browser console for errors
- Verify API key is valid
- Ensure `backend/world.php` is accessible 