# Badal.dev — Live portfolio (V5) 
https://badal-portfolio-14.netlify.app

## Run locally
Extract the ZIP. Open this folder in VS Code. Open index.html, or run `python -m http.server 8000` and visit http://localhost:8000. All screenshots and PDFs are included. The contact form deliberately does not send from localhost or file preview.

## Publish on Netlify (recommended)
1. Before publishing, inspect the résumé (personal phone/email) and sponsorship certificate (student PRNs, names and signature). The original PDFs are included unchanged as requested. Obtain permission to publish third-party details or replace the certificate with a privacy-redacted copy. Review all screenshots for confidential information. Dashboard demo values and UI concepts are labeled.
2. Sign in to https://app.netlify.com/drop using your account (preferably badallad67@gmail.com). Drag the extracted Badal_Portfolio_V5 folder, the one containing index.html, to the drop area. No build command or npm is needed.
3. Open the new project in Netlify. Go to Forms and enable form detection if not already enabled. Redeploy the same folder via the Deploys page. Confirm the `contact` form appears in Active forms. If it does not, check the official setup guide below.
4. In Forms > Submission notifications, select Add notification > Email notification. Select the `contact` form and set recipient to badallad67@gmail.com. If the recipient is not a team member, confirm the verification email if available, or use that email as an active team member.
5. Open the actual public URL and submit a test message. Confirm the thank-you page, the submission under Forms and the notification in your Gmail inbox (also check Spam). Until the notification is enabled/verified, Gmail delivery is not guaranteed. The site is not yet deployed by ChatGPT.
6. Choose a project name / custom domain in Netlify if desired; share the actual assigned public URL on LinkedIn, GitHub and your résumé. A name such as badal-lad is an example only, subject to availability. Review current Netlify plan limits and costs in your account.

Official guides: https://docs.netlify.com/manage/forms/setup/ and https://docs.netlify.com/manage/forms/notifications/ and https://docs.netlify.com/deploy/create-deploys/ .

## Contact flow
Static HTML POST form -> Netlify Forms -> verified submission in dashboard -> email notification to your configured inbox. The visitor email field is named `email` for Reply-To. Honeypot spam filtering is included. No Gmail password, API key, mailto draft or client-side email service is required. The thank-you page confirms submission, not email delivery. Do not use GitHub Pages alone for this form; it does not process Netlify Forms. You can still store your code on GitHub and connect the repo to Netlify for updates.

## Included
- index.html: complete portfolio with existing responsive dark/cyan design, filters, case studies and direct GitHub links.
- thank-you.html: form submission confirmation.
- logo.webp, profile_img.webp: supplied branding.
- screenshots/: all seven supplied project images; click for full resolution. The screenshot of the old contact form is not a project asset and is intentionally excluded.
- documents/: original resume and sponsorship certificate.

Social links are extracted from the supplied CV. The displayed hackathon rank was aligned to the CV (3rd); if the 2nd rank was a separate event, update both the CV and website as appropriate. Internship history retained from supplied HTML. The certificate is labeled as sponsorship/endorsement, not an employment offer. Images are static previews, not live dashboards.

## Update content
Edit index.html for text, links, and project cards. Replace files in screenshots/ or documents/ with the same filenames, or update href/src attributes. For changes, upload the updated folder again to the same Netlify project or connect a GitHub repository. Test every link and form after deploying.

## Motion and 3D effects (V5)
`animations.css` adds a staggered hero entrance, ambient glow, floating avatar, perspective hover effects, screenshot zoom, button and navigation transitions, and supported-browser scroll reveals. It uses CSS only, keeps the original JavaScript and Netlify form unchanged, and respects reduced-motion preferences. Edit this file to tune effects, or remove its stylesheet link in index.html to revert to the V4 look.
