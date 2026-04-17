# CVL Training Hub - Deployment Instructions

## Quick Deployment (Netlify Drop)

1. **Download the zip file** containing this app
2. **Go to Netlify Drop**: https://app.netlify.com/drop
3. **Drag and drop** the zip file onto the page
4. **Get your live URL** instantly (e.g., `https://amazing-name-123456.netlify.app`)
5. **Share the link** with your students

## Alternative Deployment Options

### GitHub Pages (Free & Permanent)
1. Create a new GitHub repository
2. Upload `index.html` to the repository 
3. Go to Settings → Pages
4. Select "Deploy from a branch" → "main"
5. Your URL: `https://yourusername.github.io/repositoryname`

### Vercel
1. Go to vercel.com
2. Create new project
3. Upload the files
4. Get instant URL

### Any Web Hosting
Simply upload `index.html` to your web hosting's public directory.

## How to Use the App

### For Instructors:
1. Open the link in your browser
2. Choose "Facilitator / Instructor"
3. Create a session code (e.g., "CVL2024")
4. Share the link + session code with students
5. Select questions to view live responses
6. Use "Reveal model answer" to show key points
7. Export CSV at the end for records

### For Students:
1. Open the link in their browser
2. Choose "Student / Trainee"
3. Enter their name and the session code
4. Select questions and submit answers
5. See their previous responses

## Technical Features

- **No installation required** - runs in any modern browser
- **Real-time updates** - responses appear automatically
- **Offline storage** - uses browser localStorage
- **Mobile friendly** - works on phones and tablets
- **Export functionality** - CSV download for record keeping

## Question Content

The app includes 25 professional CVL training questions covering:
- **Block A**: Foundations (provable debt, priorities, set-off)
- **Block B**: Secured creditors & waterfall (prescribed part, ROT)
- **Block C**: Employee claims (preferential amounts, director wages)
- **Block D**: Antecedent transactions (preferences, undervalue)
- **Exercises**: Practical case studies and calculations

Each question includes model answers with key legal points and case references.

## Support

The app is self-contained in a single HTML file - no server required, no databases needed. It uses browser storage to sync responses between participants in the same session.

Perfect for MS Teams screen sharing, Zoom presentations, or any training environment where students have browser access.
