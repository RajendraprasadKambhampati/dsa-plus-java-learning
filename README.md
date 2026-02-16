# 168-Day Java & DSA Learning Tracker Website

A complete, fully functional learning tracker website to help you master Java and Data Structures & Algorithms in 168 days.

## 🌟 Features

### ✅ Complete Learning Plan
- All 168 days pre-loaded with topics and practice problems
- Organized into 4 phases: Foundation, Intermediate, Advanced, Mastery
- 24 weeks of structured learning

### 📊 Progress Dashboard
- Real-time statistics (days completed, problems solved, hours studied)
- Visual progress bars for each phase
- Study streak tracking
- Recent activity feed

### 💻 Problem Tracker
- Add and track LeetCode problems
- Filter by difficulty (Easy, Medium, Hard)
- Mark problems as solved
- Direct links to problems

### 🚀 Project Portfolio
- Document your projects
- Track project status (Planning, In Progress, Completed)
- Add GitHub links
- Showcase your work

### 📝 Study Notes
- Create notes organized by topic
- Search through your notes
- Document your learnings

### 🎨 Beautiful Design
- Modern, professional interface
- Dark/Light theme toggle
- Fully responsive (mobile, tablet, desktop)
- Smooth animations

### 💾 Data Management
- Automatic saving to browser storage
- Export your progress as JSON
- Import previous backups
- Never lose your data

## 🚀 Quick Start

### Method 1: Open Locally (Easiest)
1. Download all files to a folder
2. Double-click `index.html`
3. Start tracking!

### Method 2: Use Live Server (Recommended for Development)
1. Install VS Code
2. Install "Live Server" extension
3. Right-click `index.html` → "Open with Live Server"

## 🌐 Deploy Your Website (FREE)

### Option 1: GitHub Pages (Recommended)
**Free hosting with custom domain support**

1. Create a GitHub account (https://github.com)
2. Create a new repository named `learning-tracker`
3. Upload all files (index.html, styles.css, script.js, data.js)
4. Go to Settings → Pages
5. Select "main" branch as source
6. Your site will be live at: `https://yourusername.github.io/learning-tracker`

**Step-by-step:**
```bash
# If you have git installed
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/learning-tracker.git
git push -u origin main
```

### Option 2: Netlify
**Drag-and-drop deployment**

1. Go to https://netlify.com
2. Sign up for free
3. Drag and drop your folder
4. Your site is live!
5. Get a free subdomain: `yourname.netlify.app`

### Option 3: Vercel
**One-click deployment**

1. Go to https://vercel.com
2. Sign up with GitHub
3. Import your repository
4. Deploy!
5. Get a free subdomain: `yourname.vercel.app`

### Option 4: Surge.sh
**Command-line deployment**

```bash
# Install surge
npm install -g surge

# Deploy
surge
# Follow prompts
```

## 📁 File Structure

```
learning-tracker/
│
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # Main functionality
├── data.js             # 168-day learning plan data
└── README.md           # This file
```

## 🎯 How to Use

### 1. Dashboard
- View your overall progress
- See stats at a glance
- Track your study streak
- View recent activity

### 2. Daily Plan
- Browse all 168 days
- Filter by phase or status
- Click any day to see details
- Mark days as complete
- Add notes and hours spent

### 3. Problem Tracker
- Click "Add Problem" to add new LeetCode problems
- Mark problems as solved
- Filter by difficulty or status
- Track your progress

### 4. Projects
- Add your Java projects
- Update project status
- Add GitHub links
- Showcase your work

### 5. Notes
- Document key concepts
- Organize by topic (Java, DSA, Algorithms, etc.)
- Search through your notes
- Build your knowledge base

## ⚙️ Customization

### Change Colors
Edit `styles.css` - look for `:root` section:
```css
:root {
    --accent-primary: #FF6B35;  /* Change main color */
    --accent-secondary: #004E89; /* Change secondary color */
}
```

### Add More Days
Edit `data.js` to add custom days:
```javascript
learningPlanData.push({
    day: 169,
    week: 25,
    phase: 4,
    title: "Your Custom Day",
    javaTopics: ["Custom Topic 1", "Custom Topic 2"],
    dsaTopics: ["Custom DSA Topic"],
    practiceProblems: ["Custom Problem"],
    restDay: false
});
```

### Modify Content
All day-by-day content is in `data.js`. Edit the first 14 days to customize, then modify the loop for days 15-168.

## 💾 Data Storage

### Automatic Saving
Your progress is automatically saved to browser localStorage every time you:
- Mark a day complete
- Add a problem/project/note
- Update any information

### Export Your Data
Click "Export Progress" to download a JSON file with all your data.

### Import Previous Data
Click "Import Progress" to restore from a backup JSON file.

### Clear All Data
Open browser console and run:
```javascript
localStorage.clear();
location.reload();
```

## 🎨 Theme Toggle

Click the sun/moon icon in the top-right corner to switch between light and dark themes.

Your preference is saved automatically.

## 📱 Mobile Support

The website is fully responsive and works perfectly on:
- 📱 Mobile phones
- 📱 Tablets
- 💻 Laptops
- 🖥️ Desktop computers

## 🔧 Troubleshooting

### Data Not Saving?
- Check if cookies/localStorage are enabled in your browser
- Try a different browser
- Make sure you're not in incognito mode

### Website Not Loading?
- Make sure all files are in the same folder
- Check browser console for errors (F12)
- Try a different browser

### Styles Not Showing?
- Clear your browser cache
- Make sure `styles.css` is in the same folder as `index.html`
- Check for typos in file names

## 🚀 Advanced Features

### Add Google Analytics
Add this to `<head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR-GA-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR-GA-ID');
</script>
```

### Add Custom Domain (GitHub Pages)
1. Buy a domain (Namecheap, GoDaddy, etc.)
2. Add `CNAME` file to repository with your domain
3. Update DNS settings to point to GitHub

### Enable PWA (Progressive Web App)
Add a `manifest.json` file to make it installable on mobile devices.

## 📚 Resources

### Learning Resources
- **Java**: https://docs.oracle.com/en/java/
- **LeetCode**: https://leetcode.com
- **GeeksforGeeks**: https://www.geeksforgeeks.org

### Development Resources
- **MDN Web Docs**: https://developer.mozilla.org
- **CSS-Tricks**: https://css-tricks.com
- **JavaScript.info**: https://javascript.info

## 🤝 Contributing

Want to improve this tracker? Here are some ideas:
- Add more day-by-day content
- Create new themes
- Add export to PDF feature
- Add print-friendly styles
- Create mobile app version

## 📝 License

Free to use for personal learning. Feel free to modify and customize!

## ⭐ Tips for Success

1. **Be Consistent**: Study every day, even if just for 1 hour
2. **Track Everything**: Mark days complete, log problems solved
3. **Review Regularly**: Use the notes section to document learnings
4. **Build Projects**: Apply what you learn in real projects
5. **Export Regularly**: Backup your progress weekly
6. **Celebrate Milestones**: Acknowledge your progress!

## 🎯 Your Journey Starts Now!

Remember:
- **168 days** = 24 weeks = 6 months of focused learning
- **Consistency beats intensity**
- **Progress > Perfection**
- **Every day counts**

Good luck on your Java & DSA journey! 🚀

---

**Questions or Issues?**
- Check browser console (F12) for errors
- Try different browser
- Clear cache and reload
- Export data before troubleshooting

**Made with ❤️ to help you succeed in your programming journey!**