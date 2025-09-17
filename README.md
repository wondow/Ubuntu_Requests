# Ubuntu Image Fetcher

A simple Python tool to download and save images from the web to a local directory.

## Features

- Downloads an image from a user-provided URL
- Saves the image to a folder named `Fetched_Images` (created if it doesn't exist)
- Handles errors gracefully (e.g., invalid URLs, network issues)
- Supports URLs with or without explicit filenames

## Requirements

- Python 3.x
- `requests` library (install via `pip install requests`)

## Usage

1. Run the script:

   ```bash
   python fetcher.py
   ```

2. When prompted, enter the URL of the image you want to download.

3. The image will be saved in the `Fetched_Images` directory.

## Example

```
Please enter the image URL: https://example.com/image.jpg
✓ Successfully fetched: image.jpg
✓ Image saved to Fetched_Images/image.jpg

Connection strengthened. Community enriched.
```

## Notes

- If the URL does not contain a filename, the image will be saved as `downloaded_image.jpg`.
- Make sure you have an active internet connection.

---

Let me know if you want me to include installation instructions or anything else!
