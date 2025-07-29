# Common Issues

## Colors Not Changing?
1. Check browser console for errors
2. Verify API key in `.env`
3. Ensure `backend/world.php` is accessible
4. Clear browser cache (Ctrl+F5)

## API Errors?
- Verify OpenWeatherMap API key
- Check `.env` file format
- Test API key at OpenWeatherMap dashboard

## Wrong Location?
- Check server IP geolocation
- Verify `backend/world.php` can access external APIs

## Debug Mode
Add to your HTML:
```html
<script>
window.WorldCSSConfig = { debug: true };
</script>
```

## Still Having Issues?
- Check demo pages work first
- Enable debug mode
- Check browser console
- Verify API key works 