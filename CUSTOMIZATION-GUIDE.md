# Birthday Website Customization Guide

## 🎯 Quick Overview
This is a single HTML file that contains everything you need. All customization happens within this one file!

---

## 📝 How to Edit Text Content

### PAGE 1: Multiple Choice Question

**Location:** Look for `<!-- PAGE 1: MULTIPLE CHOICE QUESTION -->`

1. **Edit the Question** (Line ~230):
```html
<div class="question-text">
    What is the best thing about birthdays?  👈 CHANGE THIS
</div>
```

2. **Edit Answer Options** (Lines ~235-240):
```html
<button class="option-btn" data-correct="false">Getting older</button>  👈 CHANGE THIS (wrong answer)
<button class="option-btn" data-correct="true">Celebrating with friends</button>  👈 CHANGE THIS (correct answer)
<button class="option-btn" data-correct="false">Counting candles</button>  👈 CHANGE THIS (wrong answer)
<button class="option-btn" data-correct="false">Math homework</button>  👈 CHANGE THIS (wrong answer)
```

**Important:** Keep `data-correct="true"` on ONLY the correct answer!

---

### PAGE 2: Image Gallery Buttons & Labels

**Button Text** (Lines ~308 & ~324):
```html
<button class="main-btn left-btn" id="leftBtn">Show Memories</button>  👈 CHANGE THIS
<button class="main-btn right-btn" id="rightBtn">View Credits</button>  👈 CHANGE THIS
```

**Arrow Label Text** (Lines ~298 & ~318):
```html
<span>Click this first!</span>  👈 CHANGE THIS (left arrow label)
<span>Then click this!</span>  👈 CHANGE THIS (right arrow label)
```

**Chat Bubble Text** (Lines ~271, ~279, ~287, ~295):
```html
<div class="chat-bubble">Memory or message #1 goes here!</div>  👈 CHANGE THIS
<div class="chat-bubble">Memory or message #2 goes here!</div>  👈 CHANGE THIS
<div class="chat-bubble">Memory or message #3 goes here!</div>  👈 CHANGE THIS
<div class="chat-bubble">Memory or message #4 goes here!</div>  👈 CHANGE THIS
```

---

### PAGE 3: Movie Credits

**Location:** Look for `<!-- PAGE 3: MOVIE CREDITS -->`

**Credits Text** (Lines ~337-358):
```html
<p class="credits-title">HAPPY BIRTHDAY!</p>  👈 CHANGE THIS

<p>Starring: Your Amazing Friend</p>  👈 CHANGE THIS

<p>Directed by: The Universe</p>  👈 CHANGE THIS

<!-- Add more <p>...</p> lines as needed -->
```

**Final Message** (Line ~362):
```html
<div class="final-message">
    Here's to another amazing year! 🎉  👈 CHANGE THIS
</div>
```

---

## 🖼️ How to Add Images

You have 3 options for adding images:

### OPTION 1: Google Drive (Recommended - Simple!)
Bday: https://drive.google.com/file/d/1l5G7DiOks-5OqxTfNMV5Z0Ah_hPUUgtF/view?usp=drive_link
1: https://drive.google.com/file/d/1jGgSX94uGaq7f0M4Q6KjpmXMk7q6Sdh9/view?usp=drive_link
2: https://drive.google.com/file/d/1U0TJHaXrZPxZU7vutkMC_7XP9MzjxVYP/view?usp=drive_link
1. Upload your image to Google Drive
2. Right-click → "Get link" → Change to "Anyone with the link"
3. Copy the file ID from the URL (the long string after `/d/`)
   - Example: `https://drive.google.com/file/d/1ABC123xyz456/view`
   - File ID is: `1ABC123xyz456`
4. Use this format in your HTML:
```html
src="https://drive.google.com/uc?export=view&id=1U0TJHaXrZPxZU7vutkMC_7XP9MzjxVYP"
```

### OPTION 2: Imgur or Other Image Hosts

1. Upload to Imgur.com (free, no account needed)
2. Right-click the image → "Copy image address"
3. Paste directly in the `src=""` attribute

### OPTION 3: Local Files (If hosting on GitHub Pages)

1. Create a folder called `images` next to your HTML file
2. Put all images in that folder
3. Reference like: `src="images/yourimage.png"`

---

## 🎨 Image Locations in the HTML

### Wrong Answer Image (Line ~244):
```html
<img src="https://via.placeholder.com/400x400/ff6b6b/ffffff?text=Wrong!+Try+Again!" 
     alt="Wrong Answer" 
     class="wrong-answer-img" 
     id="wrongImg">
```
👆 Replace the `src="..."` with your image URL

### Center Image (Line ~256):
```html
<img src="https://via.placeholder.com/300x300/667eea/ffffff?text=Center+Image" 
     alt="Center Image" 
     class="center-image">
```
👆 Replace the `src="..."` with your image URL

### Surrounding Images (Lines ~264, ~272, ~280, ~288):
```html
<img src="https://via.placeholder.com/180x180/764ba2/ffffff?text=Image+1" 
     alt="Image 1" 
     style="width: 100%; border-radius: 10px;">
```
👆 Replace each `src="..."` with your image URLs (4 total images)

---

## 🚀 How to Deploy & Send the Link

### METHOD 1: GitHub Pages (Recommended - Free & Easy)

1. **Create a GitHub account** (if you don't have one): github.com
2. **Create a new repository:**
   - Click the "+" in top right → "New repository"
   - Name it: `birthday-[friend-name]` (e.g., `birthday-sarah`)
   - Make it PUBLIC
   - Click "Create repository"

3. **Upload your file:**
   - Click "uploading an existing file"
   - Drag your `birthday-website.html` file
   - **IMPORTANT:** Rename it to `index.html` before uploading
   - Scroll down and click "Commit changes"

4. **Enable GitHub Pages:**
   - Go to repository Settings → Pages (left sidebar)
   - Under "Source", select "main" branch
   - Click "Save"
   - Wait 1-2 minutes

5. **Get your link:**
   - Your website will be at: `https://[your-username].github.io/birthday-[friend-name]/`
   - Example: `https://johnsmith.github.io/birthday-sarah/`

### METHOD 2: Netlify Drop (Alternative - Even Easier!)

1. Go to: **drop.netlify.com**
2. Drag your HTML file (must be named `index.html`)
3. Get instant URL like: `https://random-name-123.netlify.app`

---

## ✅ Testing Before Sending

1. Open the HTML file in your browser (just double-click it)
2. Test the multiple choice question
3. Check that wrong answers show the error image
4. Verify the correct answer takes you to page 2
5. Test the left button (images should descend)
6. Test the right button (credits should scroll)
7. Make sure all images load properly

---

## 🎨 Quick Customization Tips

### Change Background Colors:
- Page 1 gradient: Line ~25 (`background: linear-gradient(...)`)
- Credits background: Line ~224 (`background: black;`)

### Change Button Colors:
- Left button: Line ~192 (`background: #667eea;`)
- Right button: Line ~197 (`background: #764ba2;`)

### Adjust Credits Speed:
- Line ~244: Change `30s` to make it faster (e.g., `20s`) or slower (e.g., `45s`)
- Line ~252: Match the same duration in the final message animation

### Adjust Image Descent Speed:
- Line ~125: Change `1.5s` to speed up or slow down the animation

---

## 🆘 Troubleshooting

**Images not showing?**
- Make sure the Google Drive link is set to "Anyone with the link"
- Try using Imgur instead
- Check that the URL ends in a valid image format (.jpg, .png, .gif)

**Credits scrolling too fast/slow?**
- Adjust the `30s` value on line ~244
- More text = increase the time (e.g., `45s`)
- Less text = decrease the time (e.g., `20s`)

**Website not loading on GitHub Pages?**
- Make sure the file is named exactly `index.html` (lowercase)
- Wait 2-3 minutes after enabling Pages
- Check that the repository is PUBLIC

---

## 📞 Need Help?

If something isn't working, check:
1. All quotation marks are closed properly
2. All `<tags>` have matching `</tags>`
3. Image URLs are valid (try opening them in a new tab)
4. The file is saved before testing

Good luck with your birthday surprise! 🎉
