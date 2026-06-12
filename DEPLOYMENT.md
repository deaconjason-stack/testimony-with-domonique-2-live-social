# Fresh Deployment Instructions

## Create a brand-new GitHub repo

Name it:

testimony-with-domonique-2-live-social

Do not add starter files.

## Push with PowerShell

Open PowerShell inside the extracted folder and run:

```powershell
git init
git add .
git commit -m "Fresh Testimony with Domonique 2.0 live social app"
git branch -M main
git remote add origin https://github.com/deaconjason-stack/testimony-with-domonique-2-live-social.git
git push -u origin main
```

## Import into Vercel

Use:

- Framework Preset: Other
- Install Command: leave blank
- Build Command: leave blank
- Output Directory: .
- Environment Variables: none required

Deploy.

## Test after deployment

1. Click Start Domonique Voice.
2. Say: Domonique command open live stage
3. Go to Ask Domonique and ask a question.
4. Confirm Domonique speaks.
5. Go to Live Stage.
6. Start Camera/Mic.
7. Submit an audience question.
8. Click Domonique Answer.
9. Publish a testimony on the Home Wall.

## Manual WebRTC test

Host:
1. Camera/Mic
2. Host: Create Offer
3. Copy Signal to guest

Guest:
1. Open same site
2. Camera/Mic
3. Paste offer
4. Guest: Accept Offer
5. Copy answer to host

Host:
1. Paste answer
2. Host: Accept Answer
