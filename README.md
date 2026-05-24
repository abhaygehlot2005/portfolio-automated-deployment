# 🚀 Abhay Gehlot — Portfolio with Auto-Deployment to AWS S3

[![Deploy to S3](https://github.com/abhaygehlot2005/portfolio/actions/workflows/deploy.yml/badge.svg)](https://github.com/abhaygehlot2005/portfolio/actions/workflows/deploy.yml)
[![Live Site](https://img.shields.io/badge/Live%20Site-Visit%20Portfolio-orange?style=flat&logo=amazon-aws)](https://portfolio-automated-deployment.s3.ap-south-1.amazonaws.com/index.html)
[![AWS S3](https://img.shields.io/badge/Hosted%20on-AWS%20S3-FF9900?style=flat&logo=amazon-s3)](https://aws.amazon.com/s3/)

> **Push code → GitHub Actions triggers → S3 auto-updates → Live site refreshes.**  
> Zero manual uploads. Ever.

---

## 🌐 Live URL

```
https://portfolio-automated-deployment.s3.ap-south-1.amazonaws.com/index.html
```

---

## 🏗️ Architecture

```
 You (Local Machine)
        │
        │  git push origin main
        ▼
 ┌─────────────────┐
 │     GitHub      │
 │  (Source Code)  │
 └────────┬────────┘
          │  Triggers on push to main
          ▼
 ┌─────────────────────────────┐
 │      GitHub Actions         │
 │                             │
 │  1. Checkout code           │
 │  2. Configure AWS creds     │
 │  3. aws s3 sync → bucket    │
 └────────────┬────────────────┘
              │  Syncs files
              ▼
 ┌─────────────────────────────┐
 │        AWS S3 Bucket        │
 │  portfolio-automated-       │
 │  deployment                 │
 │  (Static Website Hosting)   │
 └────────────┬────────────────┘
              │  Serves over HTTP
              ▼
        👤 End Users
```

---

## 📁 Repository Structure

```
portfolio/
├── index.html                        # Your portfolio (single file)
├── README.md                         # This file
└── .github/
    └── workflows/
        └── deploy.yml                # GitHub Actions CI/CD pipeline
```

---

## ⚙️ GitHub Actions Workflow

File: `.github/workflows/deploy.yml`

```yaml
name: Deploy Portfolio to AWS S3

on:
  push:
    branches:
      - main

jobs:
  deploy:
    name: Upload to S3
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1

      - name: Deploy to S3
        run: |
          aws s3 sync . s3://portfolio-automated-deployment \
            --exclude ".git/*" \
            --exclude ".github/*" \
            --exclude "README.md" \
            --delete
```

### How it works

| Step | What happens |
|------|-------------|
| `on: push → main` | Any commit pushed to `main` triggers the pipeline |
| `actions/checkout@v4` | GitHub runner clones your repo |
| `configure-aws-credentials@v4` | Authenticates to AWS using your GitHub Secrets |
| `aws s3 sync` | Uploads changed files to S3, deletes removed ones |
| `--delete` | Keeps S3 in perfect sync — nothing stale ever stays |

---

## 🔐 GitHub Secrets Setup

You need to add **2 secrets** to your GitHub repository:

### Step 1 — Create IAM User on AWS

1. Go to **AWS Console → IAM → Users → Create User**
2. Name it `github-portfolio-deployer`
3. Attach policy: **`AmazonS3FullAccess`** *(or a scoped policy below)*
4. Go to **Security Credentials → Create Access Key**
5. Choose **"Application running outside AWS"**
6. Copy the **Access Key ID** and **Secret Access Key**

#### Recommended Scoped IAM Policy (more secure than full access)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::portfolio-automated-deployment",
        "arn:aws:s3:::portfolio-automated-deployment/*"
      ]
    }
  ]
}
```

### Step 2 — Add Secrets to GitHub

1. Open your repo on GitHub
2. Go to **Settings → Secrets and variables → Actions**
3. Click **New repository secret** and add:

| Secret Name | Value |
|-------------|-------|
| `AWS_ACCESS_KEY_ID` | Your IAM Access Key ID |
| `AWS_SECRET_ACCESS_KEY` | Your IAM Secret Access Key |

---

## 🪣 S3 Bucket Configuration

Your bucket: `portfolio-automated-deployment` (Region: `ap-south-1`)

### Enable Static Website Hosting

1. Go to **S3 → Your Bucket → Properties**
2. Scroll to **Static website hosting → Edit**
3. Select **Enable**
4. Set **Index document**: `index.html`
5. Set **Error document**: `index.html`
6. Save

### Set Bucket Policy (Public Read)

Go to **Permissions → Bucket Policy** and paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::portfolio-automated-deployment/*"
    }
  ]
}
```

> **Note:** Make sure **Block all public access** is turned **OFF** for this bucket.

---

## 🚢 Deployment Flow — Step by Step

```bash
# 1. Make changes to your portfolio
vim index.html

# 2. Stage and commit
git add .
git commit -m "feat: update projects section"

# 3. Push to main
git push origin main

# 4. GitHub Actions auto-triggers (check progress):
#    GitHub → Your Repo → Actions tab

# 5. ~30 seconds later, live site is updated ✅
```

---

## 📊 CI/CD Pipeline Status

Check your pipeline runs at:
```
https://github.com/abhaygehlot2005/<your-repo-name>/actions
```

Each run shows:
- ✅ **Checkout** — code fetched
- ✅ **AWS Auth** — credentials verified
- ✅ **S3 Sync** — files uploaded, time taken, bytes transferred

---

## 🔧 Local Development

No build step needed. It's pure HTML/CSS/JS.

```bash
# Clone the repo
git clone https://github.com/abhaygehlot2005/<your-repo-name>.git
cd <your-repo-name>

# Open directly in browser
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

---

## 💡 Future Improvements

- [ ] Add **CloudFront CDN** in front of S3 for HTTPS + custom domain
- [ ] Add **cache invalidation** step in Actions when CloudFront is added
- [ ] Add a **staging branch** (`dev`) that deploys to a separate test bucket
- [ ] Add **Lighthouse CI** step to check performance score on every push

---

## 👤 Author

**Abhay Gehlot**  
B.Tech CSE @ JIET Jodhpur | AWS Certified Cloud Practitioner  
📧 abhaygehlot2005@gmail.com  
🔗 [GitHub](https://github.com/abhaygehlot2005) · [LinkedIn](https://www.linkedin.com/in/abhay-gehlot-651754292)

---

*Built with HTML, CSS & JS. Deployed automatically via GitHub Actions → AWS S3.*
