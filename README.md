# Mack Ramirez — Portfolio (Hosted on AWS S3)

A simple, fast personal portfolio site built with plain **HTML and CSS** — no frameworks, no build step — and deployed as a **static website on an Amazon S3 bucket**.

This README documents both the site itself and, more importantly, **my work hosting it on AWS S3** as a hands-on cloud project.

🔗 **Live site:** `http://<your-bucket-name>.s3-website-<region>.amazonaws.com`
*(replace with your actual S3 website endpoint once deployed)*

---

## What I'm Doing

I wanted a real, public-facing project that proves I can:

1. **Build a clean, responsive website** from scratch with semantic HTML and modern CSS.
2. **Deploy and host it on AWS** using Amazon S3 static website hosting.
3. **Configure cloud infrastructure** — buckets, permissions, public access, and bucket policies — correctly and securely.

The goal is to show the *full path* from code on my machine to a live URL anyone can visit.

---

## The Site

A single-page portfolio with four sections:

| Section | Purpose |
|---------|---------|
| **Hero** | Intro + call-to-action buttons (Hire Me / View My Work) |
| **About** | Short bio |
| **Projects** | A responsive grid of project cards (with image placeholders) |
| **Contact** | A contact form + direct email link |

### Tech
- **HTML5** — semantic, accessible markup
- **CSS3** — custom properties (CSS variables), Flexbox, CSS Grid, `clamp()` for fluid typography, a sticky blurred header, and a dark theme
- **No JavaScript framework** — keeps it lightweight and perfect for static hosting

### Files
```
.
├── index.html    # Page structure and content
├── styles.css    # All styling (dark theme, responsive layout)
└── README.md     # This file
```

---

## Hosting It on AWS S3 — Step by Step

This is the part I want to showcase. Below is exactly how I took these files and turned them into a live website on S3.

### 1. Create the S3 bucket
- Go to the **S3 console** → **Create bucket**.
- **Bucket name:** must be globally unique (e.g. `mack-portfolio-awss3`). For a website endpoint you typically name it after your domain.
- **Region:** pick the one closest to your audience.

### 2. Upload the site files
- Open the bucket → **Upload** → add `index.html` and `styles.css`.
- Keep the same file/folder structure as the repo so the relative `styles.css` link resolves.

Or from the command line with the AWS CLI:

```bash
aws s3 sync . s3://mack-portfolio-awss3 \
  --exclude "README.md" \
  --exclude ".git/*"
```

### 3. Enable static website hosting
- Bucket → **Properties** tab → scroll to **Static website hosting** → **Edit**.
- Choose **Enable**.
- **Index document:** `index.html`
- **Error document:** `index.html` (optional — handy for single-page setups)
- Save. AWS now gives you a **bucket website endpoint** URL.

### 4. Allow public read access
By default S3 blocks public access. To serve a public website:

- Bucket → **Permissions** tab → **Block public access (bucket settings)** → **Edit** → uncheck **Block all public access** → confirm.

### 5. Add a bucket policy
Under **Permissions** → **Bucket policy**, add a policy that lets anyone read the objects:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mack-portfolio-awss3/*"
    }
  ]
}
```

> Replace `mack-portfolio-awss3` with your bucket name. The `/*` is required — it grants read access to the **objects** in the bucket, not the bucket itself.

### 6. Visit the live site
Open the **static website endpoint** from step 3:

```
http://mack-portfolio-awss3.s3-website-<region>.amazonaws.com
```

That's the deployed portfolio. 🎉

---

## Updating the Site

After editing `index.html` or `styles.css`, re-upload (or re-sync):

```bash
aws s3 sync . s3://mack-portfolio-awss3 \
  --exclude "README.md" \
  --exclude ".git/*"
```

Changes are live immediately (allow a few seconds for propagation).

---

## What I Learned / Demonstrated

- **S3 is more than file storage** — it can host an entire static website with no servers to manage.
- **The difference between "Block Public Access" and a bucket policy** — you need *both* configured correctly for a public site.
- **IAM/resource policies** — writing a least-privilege JSON policy that grants only `s3:GetObject`.
- **The S3 website endpoint vs. the REST endpoint** — only the *website* endpoint serves `index.html` for the root path.
- A full **deploy workflow** from local files → cloud → public URL.

---

## Possible Next Steps

- Put **Amazon CloudFront** in front of the bucket for HTTPS + a global CDN.
- Add a **custom domain** via Route 53.
- Automate deploys with a **GitHub Actions** workflow that runs `aws s3 sync` on push.

---

## License

Personal project © 2026 Mack Ramirez. Feel free to use the structure as a reference for your own S3-hosted site.
