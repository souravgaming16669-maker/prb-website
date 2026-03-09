# Custom Esports Hub

This is a Vite + React + TypeScript + Tailwind CSS project duplicated from the original repository to provide a clean, unbranded template for your esports team.

## Getting Started

1. Set your custom branding imagery in `src/assets/`.
2. Update contact emails in the `JerseySection` and `RecruitingSection` components.
3. Replace placeholder text and descriptions with your own team's details.

### Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Run the development server:**
   ```bash
   npm run dev
   ```

### Deployment

This code is ready to be published to a free custom URL on services like Vercel or Netlify.

To deploy on Vercel:
1. Initialize a Git repository and push your project to GitHub.
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/your-username/your-repo-name.git
   git push -u origin main
   ```
2. Create an account on [Vercel](https://vercel.com/) (using your GitHub account).
3. Import your newly published GitHub repository. Vercel will auto-detect Vite and set up the build command (`npm run build`) and output directory (`dist`) automatically.
4. Click **Deploy**. Your custom URL will be ready in seconds!
