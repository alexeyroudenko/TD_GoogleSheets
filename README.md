# TD_GoogleSheets: Using Google Sheets in TouchDesigner

## Overview
TD_GoogleSheets is a TouchDesigner extension/module that enables integration with Google Sheets. It allows you to read, write, and update data in Google Sheets directly from your TouchDesigner projects, making it easy to synchronize data between your visual projects and cloud spreadsheets.

## Features
- Read data from Google Sheets into TouchDesigner tables or DATs
- Write and update data in Google Sheets from TouchDesigner
- Automate data flows between TouchDesigner and Google Sheets
- Use Google Sheets as a remote configuration or data source

## Installation
1. Place the `TD_GoogleSheets.tox` file in your TouchDesigner project or in the `/Modules/release/` directory.
2. Add the extension to your project by dragging the `.tox` file into your network.
3. Configure authentication (see below).

## Authentication Setup
Google Sheets API requires authentication via OAuth2. You will need to:
1. Create a Google Cloud project and enable the Google Sheets API.
2. Download your credentials (`credentials.json`).
3. Place the credentials file in a known location and reference it in your TouchDesigner configuration.

## Usage
### Reading Data
Use the provided Python extension (`TD_GoogleSheetsExt.py`) to connect and read data from a specified sheet and range. Example:
```python
sheet = op('TD_GoogleSheets')
data = sheet.read('Sheet1!A1:D10')
```

### Writing Data
You can write data back to Google Sheets using:
```python
sheet.write('Sheet1!A2', [['Hello', 'World']])
```

### Configuration
Edit the config files in `Configs/General/` or `Configs/Local/` to set up your sheet IDs, ranges, and credentials path.

## Example Applications
- Remote control and configuration of TouchDesigner projects
- Logging and monitoring project data in real time
- Collaborative data editing for interactive installations

## Troubleshooting
- Ensure your credentials file is valid and accessible
- Check that the Google Sheets API is enabled in your Google Cloud project
- Review logs in `logs/Project_logger.log` for error messages

## License
This project is provided under the MIT License.

## Credits
Developed by the TouchDesigner community. Contributions welcome!
