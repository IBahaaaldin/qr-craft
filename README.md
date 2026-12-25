# QR Craft

Turn a link, some text or a file into a QR code, with your own colour and dot style.

**[Try it](https://ibahaaaldin.github.io/qr-craft/)**

![An orange QR code made from a link](preview.webp)

## Features

- **Three inputs.** Paste a link, type plain text, or upload a file such as a Word, Excel, PowerPoint, PDF or image file.
- **Your colours.** Pick one of six presets or any custom colour.
- **Three styles.** Square, rounded or circle dots.
- **Export.** Download the code as PNG or SVG, or copy the link it points to.
- **Open in the right app.** For uploaded files, the code can lead to a small page that offers to open the file in Word, Excel, PowerPoint or a PDF reader. You can switch this off.

## Before you upload a file

Links and text stay in your browser. **Files don't:** a QR code can only hold a link, so the file is uploaded to a public file host ([Filebin](https://filebin.net), or [Gofile](https://gofile.io) if that fails) and the code points there. Anyone with the code can open the file, and the host decides how long it stays online. Don't upload anything private.

For a file you want to control, share it from Google Drive, OneDrive or Dropbox and paste that link instead.

## Run it locally

There is nothing to build or install.

```bash
git clone https://github.com/IBahaaaldin/qr-craft.git
cd qr-craft
npx serve .
```

Then open the address it prints.

## Project structure

```text
index.html    The generator: inputs, styling, drawing and export
open.html     The page a scanned file code leads to
vendor/       The QR library, kept in the repository so it loads without a CDN
preview.webp  The picture above
```

## Built with

Plain HTML, CSS and JavaScript, with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) to make the codes.

## Author

**Bahaa Mohammed**: [portfolio](https://ibahaaaldin.github.io) · [GitHub](https://github.com/IBahaaaldin)
