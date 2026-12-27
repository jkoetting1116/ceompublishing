# CEOM Publishing (`ceompublishing.com`)

Static editorial website for **CEOM Publishing**, designed to host on **AWS Amplify Hosting** connected to **Route 53**.

## Local Preview
Open `index.html` directly in your browser, or run a quick local server:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

## Deploying to GitHub & AWS Amplify
1. Create an empty repository named `ceompublishing` under `https://github.com/jkoetting1116`.
2. Push this folder to GitHub:
   ```bash
   git init -b main
   git add .
   git commit -m "Initial CEOM Publishing website"
   git remote add origin https://github.com/jkoetting1116/ceompublishing.git
   git push -u origin main
   ```
3. In the **AWS Console → AWS Amplify → Create new app**, connect `jkoetting1116/ceompublishing` (`main` branch) and deploy.
4. In **Amplify → Hosting → Custom domains**, select `ceompublishing.com` from Route 53.
