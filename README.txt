# Marvin Paul Sebudde - Netlify Deployment Instructions

## 🚀 Deploy to Netlify
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the entire ZIP folder contents (not the zip file itself)
3. Netlify will instantly publish your site at a live URL.

## 📨 Setup Contact Form (Web3Forms)
1. Sign up at [https://web3forms.com](https://web3forms.com)
2. Copy your access key
3. In `index.html`, replace this line:
   ```html
   <input type="hidden" name="access_key" value="REPLACE_WITH_YOUR_WEB3FORMS_ACCESS_KEY">
   ```
   with your actual access key

## 📄 Add Your CV
1. Upload your PDF CV to the root or `assets` folder (e.g., `Marvin_Paul_CV.pdf`)
2. In `script.js`, update the `downloadCV()` function with the actual file path:
   ```js
   const cvUrl = 'Marvin_Paul_CV.pdf'; // Update if placed in a subfolder
   ```

You're all set!