# --healthyhabit-plus-onboarding
mkdir healthyhabit-plus-onboarding
cd healthyhabit-plus-onboarding
# initialize git
git init
# create package.json and install deps (example)
npm init -y
npm install next react react-dom tailwindcss postcss autoprefixer supabase-js stripe axios clsx
npm install -D typescript @types/react eslint prettier
npx tailwindcss init -p
git add .
git commit -m "Initial scaffold: onboarding API, habit pool, UI components"
git branch -M main
git remote add origin <GITHUB_REPO_URL>
git push -u origin main
# set env vars in your shell or .env.local
npm run dev
# open http://localhost:3000
