# Multi-Timezone Digital Clock

A beautiful, responsive digital clock application that displays the current time in 12 different time zones around the world.

## Features

- **Real-time Updates**: Clock displays update every second
- **Multiple Time Zones**: Shows time for 12 major cities worldwide
- **Timezone Information**: Displays UTC offset for each timezone
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Beautiful gradient background with smooth hover effects
- **24-hour and 12-hour Formats**: Displays both formats with AM/PM indicator
- **Date Display**: Shows the current date for each timezone

## Included Time Zones

1. **New York** (America/New_York)
2. **Los Angeles** (America/Los_Angeles)
3. **London** (Europe/London)
4. **Paris** (Europe/Paris)
5. **Tokyo** (Asia/Tokyo)
6. **Sydney** (Australia/Sydney)
7. **Dubai** (Asia/Dubai)
8. **Singapore** (Asia/Singapore)
9. **Hong Kong** (Asia/Hong_Kong)
10. **Mumbai** (Asia/Kolkata)
11. **Toronto** (America/Toronto)
12. **São Paulo** (America/Sao_Paulo)

## How to Use

1. Open `index.html` in a web browser
2. The clock will automatically display the current time in all 12 time zones
3. Times update in real-time every second

## Customization

To add or change time zones, edit the `timezones` array in `script.js`:

```javascript
const timezones = [
    { name: 'City Name', tz: 'Continent/City' },
    // Add more timezones here
];
```

Timezone identifiers should follow the IANA timezone database format (e.g., `America/New_York`, `Europe/London`).

## Files

- **index.html** - Main HTML structure
- **styles.css** - Styling and responsive layout
- **script.js** - Clock logic and timezone handling
- **README.md** - Documentation

## Browser Compatibility

Works on all modern browsers that support:
- JavaScript ES6+
- CSS Grid
- Intl API for timezone handling

## Technical Details

The application uses:
- **Intl.DateTimeFormat API** - For accurate timezone conversions
- **CSS Grid** - For responsive clock layout
- **JavaScript setInterval** - For real-time updates

## License

This project is open source and available for personal and educational use.
