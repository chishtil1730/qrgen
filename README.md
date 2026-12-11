# Static QR Code Generator

This is a static website. No Python backend, API routes, build command, or environment variables are needed.

## Deploy
1. Upload the contents of this folder to a GitHub repository (index.html must be at the repository root).
2. Import the repository into Vercel.
3. In Vercel, use Framework Preset: Other; leave Build Command and Output Directory empty/default.
4. Deploy. Open the root URL.

QR generation runs in the browser. The QRCode.js library is loaded from cdnjs, so visitors need internet access.
