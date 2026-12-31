# Praxiva Healthcare

A responsive, static website project for **Praxiva Healthcare**, designed to be hosted on **Cloudflare Pages** and served from the custom domain `https://praxivahealthcare.com/`.

> **Project status:** This README documents the recommended project structure and deployment process. Replace all sample contact details and placeholder content with verified business information before publishing. Do not publish unverified doctor profiles, registrations, certifications, treatment claims, or medical advice.

## Website sections

The website is intended to include:

- Home — introduction and primary call to action.
- About — company background and mission.
- Services — healthcare services offered by Praxiva Healthcare.
- Specialities — verified specialities or focus areas.
- Why Choose Us — factual reasons to choose the organisation.
- Contact — address, phone, email, and contact form.

The site should be responsive across desktop, tablet, and mobile screen sizes.

## Recommended project structure

For a plain HTML, CSS, and JavaScript site, keep `index.html` at the top level of the directory Cloudflare Pages publishes:

```text
Praxiva-Healthcare/
├── index.html
├── about.html                 # Optional, if using separate pages
├── services.html              # Optional, if using separate pages
├── contact.html               # Optional, if using separate pages
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
├── _headers                   # Optional Cloudflare Pages response headers
├── _redirects                 # Optional Cloudflare Pages redirects
└── README.md
```

**Important:** The structure above is a guide. If the actual website uses different filenames or folders, update the links and Cloudflare output-directory setting to match. Do not put the published website inside an extra nested folder unless you configure that folder as the build output directory.

## Run the website locally

No build step is required for a plain static HTML/CSS/JavaScript website.

1. Download or clone this repository.
2. Open a terminal in the project directory (the directory containing `index.html`).
3. Start a local web server:

   **Windows, macOS, or Linux (Python 3):**

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000/` in a browser.
5. Check the browser developer console and Network tab for missing assets or JavaScript errors.

If the `python` command is not available on Windows, try `py -m http.server 8000`.

## Deploy to Cloudflare Pages using GitHub

### 1. Push the project to GitHub

Create a new GitHub repository, then run these commands from the project directory:

```bash
git init
git add .
git commit -m "Initial Praxiva Healthcare website"
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/YOUR-REPOSITORY-NAME.git
git push -u origin main
```

Before running the `git remote add origin` command, replace `YOUR-GITHUB-USERNAME` and `YOUR-REPOSITORY-NAME` with your actual GitHub username and repository name.

### 2. Create a Cloudflare Pages project

1. Sign in to the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Open **Workers & Pages**.
3. Choose **Create application** and then the Pages option to connect an existing Git repository.
4. Connect GitHub and select the Praxiva Healthcare repository.
5. Configure the build settings as shown below.

### 3. Cloudflare Pages build settings

For this project, assuming `index.html` is in the Git repository root:

| Setting | Value |
|---|---|
| Framework preset | **None** / **No framework** |
| Production branch | `main` |
| Root directory | `/` (repository root; leave the default) |
| Build command | Leave blank for a no-build static site. If the dashboard requires a command, use `exit 0`. |
| Build output directory | `.` (repository root, where `index.html` is located) |

Save the settings and deploy. When deployment completes, open the generated `*.pages.dev` address and verify that the homepage loads before connecting the custom domain.

> **404 prevention:** Cloudflare Pages expects a top-level `index.html` in the published output directory. If the build output directory points to the wrong folder, or if `index.html` is nested one level deeper than expected, the site may return a 404 page.

## Connect `praxivahealthcare.com`

1. First confirm that the Cloudflare Pages deployment works on its `*.pages.dev` address.
2. In Cloudflare, open **Workers & Pages** → your Pages project → **Custom domains**.
3. Select **Set up a custom domain** and enter `praxivahealthcare.com`.
4. Follow the setup instructions shown in Cloudflare.
5. For an apex/root domain such as `praxivahealthcare.com`, Cloudflare requires the domain to be added as a Cloudflare zone and its nameservers to point to the Cloudflare nameservers assigned to that zone. If the domain is registered elsewhere, update the nameservers at that registrar as instructed by Cloudflare.
6. Also add `www.praxivahealthcare.com` as a custom domain if you want the `www` version to work. Configure a redirect to your preferred canonical hostname if required.
7. Wait for Cloudflare to show the custom domain as active, then test both `https://praxivahealthcare.com/` and `https://www.praxivahealthcare.com/`.

Do not guess or manually enter an arbitrary server IP address. Follow the DNS records and nameserver values shown in your Cloudflare account. If existing email services use the domain, take care not to remove or overwrite their MX, SPF, DKIM, or DMARC records while changing DNS settings.

## Troubleshooting HTTP 404 errors

If the deployed website displays `HTTP ERROR 404`, check these items in order:

1. **Check the Pages preview URL:** Open the project's `*.pages.dev` URL. If it also returns 404, the problem is likely in the repository contents or build configuration rather than the custom domain.
2. **Check the published root:** Confirm that `index.html` is in the exact directory configured as the Build output directory.
3. **Check the output directory:** For this repository structure, use `.` when `index.html` is at the repository root. If the site files are in a folder such as `site/`, set the output directory to `site` instead.
4. **Check the deployment log:** In the Cloudflare Pages project, open the latest deployment and review the build and deploy logs for errors.
5. **Check GitHub:** Confirm that `index.html`, the `assets` folder, and all required pages are committed and pushed to the production branch (`main`).
6. **Check file-name case:** Hosting is case-sensitive. `Index.html` and `index.html` are different filenames; use lowercase `index.html`.
7. **Check asset paths:** Prefer paths such as `./assets/css/style.css` and `./assets/js/script.js` for files relative to the site root. Confirm every referenced file exists and is committed.
8. **Check custom-domain status:** If `*.pages.dev` works but the custom domain does not, verify the domain is attached under **Custom domains** and that Cloudflare's DNS/nameserver setup is complete.
9. **Check redirects and rules:** Review `_redirects`, Cloudflare Redirect Rules, and any Worker routes for rules that may send requests to a missing path.
10. **Retest after changes:** Push the fix, wait for the new deployment to finish, and test the Pages preview URL before retesting the custom domain.

## Contact form and privacy notice

A static HTML form can validate fields in the browser, but **HTML, CSS, and JavaScript alone cannot securely receive, store, or email form submissions**. To make the contact form deliver messages, connect it to a trusted form-processing provider or implement a Cloudflare Pages Function/Worker with secure server-side handling.

- Do not put private API keys, email credentials, or secret tokens in frontend JavaScript.
- Do not collect medical records, symptoms, prescriptions, or other sensitive health information through an unprotected general contact form.
- Add a privacy notice explaining what contact information is collected and how it is used.
- Test the form's success and failure states after connecting a backend or form provider.

Until a submission service is connected and tested, label the form clearly as a demonstration or provide a working phone/email contact method instead.

## Before publishing checklist

- [ ] Replace all phone, email, address, and business-detail placeholders with verified information.
- [ ] Verify every service and speciality description; remove claims that cannot be substantiated.
- [ ] Confirm `index.html` is at the top level of the published output directory.
- [ ] Check all navigation links and page routes.
- [ ] Confirm all images and CSS/JavaScript assets load successfully.
- [ ] Test the layout on mobile, tablet, and desktop.
- [ ] Check the browser console and Network tab for errors.
- [ ] Connect and test the contact form submission service, or clearly mark the form as not yet active.
- [ ] Add a privacy policy and any other legally required website notices.
- [ ] Verify both the `*.pages.dev` deployment and the custom domain over HTTPS.

## Useful documentation

- [Cloudflare Pages — Static HTML deployment](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)
- [Cloudflare Pages — Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Cloudflare Pages — Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Cloudflare Pages — Custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)
- [Cloudflare Pages — Headers](https://developers.cloudflare.com/pages/configuration/headers/)

## License

Add the license that applies to this project before making the repository public. If this is a proprietary business website, do not add an open-source license unless you intend to grant those permissions.
