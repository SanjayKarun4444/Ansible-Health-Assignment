# Markdown to Google Doc Converter

A Python script (Colab notebook) to convert meeting notes in markdown format into a well-formatted Google Doc, maintaining headings, bullet levels, checkboxes, assignee mentions, and footer styling.

## Features

- Heading and section mapping
- Nested bullet and checkbox preservation
- Assignee highlighting
- Special footer styling
- Secure Google OAuth authentication

## Setup

1. **Create Google Cloud Project & OAuth Credentials**  
   - Visit https://console.cloud.google.com/apis/
   - Enable "Google Docs API"
   - Create OAuth 2.0 Client ID credentials (Desktop app)
   - Download `client_secrets.json`

2. **Running in Colab**
   - Upload `client_secrets.json` to Colab
   - Run the notebook: `markdown2googledoc.ipynb`
   - Authorize when prompted
   - The Doc URL will be printed on success

## Dependencies

- `google-api-python-client`
- `google-auth-httplib2`
- `google-auth-oauthlib`
- `markdown2`

Install via Colab `%pip install` cells, or with pip.

## Error Handling

- Handles Google Docs API authentication failures
- Reports batchUpdate errors clearly
