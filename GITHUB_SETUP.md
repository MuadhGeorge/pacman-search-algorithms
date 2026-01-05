# GitHub Repository Setup Instructions

Your project has been initialized with Git and is ready to be pushed to GitHub!

## Steps to Create and Push to GitHub:

1. **Create a new repository on GitHub:**
   - Go to https://github.com/new
   - Repository name: `pacman-search-algorithms` (or any name you prefer)
   - Description: "Pacman AI project implementing DFS, BFS, UCS, and A* search algorithms"
   - Choose Public or Private
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
   - Click "Create repository"

2. **Push your code to GitHub:**
   After creating the repository, GitHub will show you commands. Run these in your terminal:

   ```powershell
   cd "C:\Users\muadh\Music\3600\Project 1"
   git remote add origin https://github.com/YOUR_USERNAME/pacman-search-algorithms.git
   git push -u origin main
   ```

   Replace `YOUR_USERNAME` with your actual GitHub username.

3. **Optional: Rename the directory:**
   Once you've closed this workspace in Cursor, you can rename the directory:
   ```powershell
   cd "C:\Users\muadh\Music\3600"
   Rename-Item -Path "Project 1" -NewName "pacman-search-algorithms"
   ```

## Current Status:
✅ Git repository initialized
✅ All files committed
✅ Branch renamed to `main`
✅ README.md created
✅ .gitignore created

You're all set! Just create the GitHub repository and push.

