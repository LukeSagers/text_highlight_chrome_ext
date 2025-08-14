# Multi-Highlight Finder Chrome Extension

A Chrome extension that extends the functionality of Command+F (or Ctrl+F) to highlight multiple search terms simultaneously on any webpage.

## Features

- **Multi-term highlighting**: Search for and highlight multiple terms at once
- **Unique colors**: Each search term gets a distinct color for easy identification
- **Privacy-focused**: No external API calls - all processing happens locally in your browser
- **Simple activation**: Click the extension icon to start highlighting
- **Easy to use**: Simple interface for entering multiple search terms
- **Responsive design**: Works on all screen sizes with dark mode support

## Installation

### Method 1: Load as Unpacked Extension (Recommended for Development)

1. Download or clone this repository to your local machine
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode" in the top right corner
4. Click "Load unpacked" and select the folder containing the extension files
5. The extension should now appear in your extensions list

### Method 2: Install from Chrome Web Store (When Available)

1. Visit the Chrome Web Store (link will be provided when published)
2. Click "Add to Chrome"
3. Confirm the installation

## Usage

### Basic Usage

1. **Activate the extension**:
   - Click the extension icon in your Chrome toolbar

2. **Enter search terms**:
   - Type multiple terms, separated by commas or line breaks
   - Example:
     ```
     patient name
     medical record
     diagnosis
     ```

3. **Highlight terms**:
   - Click the "Highlight" button to search and highlight all terms
   - Each term will be highlighted with a unique color

4. **Clear highlights**:
   - Click the "Clear" button to remove all highlights
   - Or use the "×" button to close the overlay

### Controls

- **Extension Icon**: Click to open/close the multi-highlight interface
- **Escape Key**: Press to close the overlay and results summary

### Supported Input Formats

The extension accepts search terms in multiple formats:

- **Line breaks**: Each line becomes a separate search term
- **Commas**: Terms separated by commas
- **Mixed**: You can combine both formats

## How It Works

1. **Content Script Injection**: The extension injects a content script into every webpage
2. **Text Node Analysis**: Uses DOM tree walkers to find text nodes containing search terms
3. **Smart Highlighting**: Replaces text nodes with highlighted spans while preserving page structure
4. **Color Coding**: Assigns unique colors to each search term for easy identification
5. **Clean Removal**: Properly restores original text when clearing highlights

## Privacy & Security

- **No external calls**: All processing happens locally in your browser
- **No data collection**: The extension doesn't collect, store, or transmit any data
- **PHI safe**: Perfect for medical, legal, or other sensitive documents
- **Open source**: Full transparency into how the extension works

## Technical Details

- **Manifest Version**: 3 (latest Chrome extension standard)
- **Permissions**: Only `activeTab` and `scripting` (minimal required permissions)
- **Content Scripts**: Automatically injected on all web pages
- **Service Worker**: Handles extension lifecycle and icon clicks
- **CSS-in-JS**: Styling is applied dynamically to avoid conflicts

## Browser Compatibility

- Chrome 88+ (Manifest V3 support)
- Edge 88+ (Chromium-based)
- Other Chromium-based browsers

## Troubleshooting

### Extension not working?

1. **Check if it's enabled**: Go to `chrome://extensions/` and ensure the extension is enabled
2. **Refresh the page**: Try refreshing the webpage after enabling the extension
3. **Check console**: Open Developer Tools (F12) and look for any error messages
4. **Permissions**: Ensure the extension has permission to run on the current page

### Highlights not appearing?

1. **Text selection**: Make sure the text you're searching for is actually text (not images)
2. **Page structure**: Some complex web applications may have unusual DOM structures
3. **Dynamic content**: Content loaded via JavaScript after page load may not be searchable

### Performance issues?

1. **Large pages**: Very long pages with lots of text may take a moment to process
2. **Many terms**: Searching for many terms simultaneously may cause slight delays
3. **Complex pages**: Pages with complex DOM structures may be slower to process

## Development

### File Structure

```
├── manifest.json          # Extension configuration
├── content.js            # Main functionality (injected into web pages)
├── background.js         # Service worker for extension lifecycle
├── popup.html           # Extension popup interface
├── styles.css           # Additional styling
└── README.md            # This file
```

### Building from Source

1. Clone the repository
2. Make your changes
3. Load as an unpacked extension in Chrome
4. Test your changes
5. Reload the extension when you make changes

### Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## License

This project is open source and available under the MIT License.

## Support

If you encounter any issues or have questions:

1. Check the troubleshooting section above
2. Review the console for error messages
3. Open an issue on the project repository
4. Ensure you're using a compatible browser version

---

**Note**: This extension is designed to be lightweight and privacy-focused. It doesn't modify your browsing experience beyond adding highlighting functionality and doesn't collect any personal data.
