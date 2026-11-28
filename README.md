# Rashid Hussain — IT & Cloud Computing Portfolio

A responsive, single-page portfolio for Rashid Hussain, a BS Information Technology student at the University of Sindh, Jamshoro. It presents academic interests, skills, project placeholders, contact details, and links to a personal CV without claiming unprovided work or qualifications.

## Student information

- **Name:** Rashid Hussain
- **Email:** [hussainrashidhussain465@gmail.com](mailto:hussainrashidhussain465@gmail.com)
- **University:** University of Sindh, Jamshoro
- **Department:** Department of Information Technology
- **Program:** BS Information Technology
- **Assignment:** Cloud Computing Additional Learning Activity

## Features

- Fourteen ordered portfolio sections, from the hero through the navigation and footer.
- Responsive layout, sticky navigation, and a keyboard-operable mobile menu.
- Dark glass-inspired visual design with cyan, blue, and purple accents.
- Profile image with an initials fallback if the image file is absent.
- CV view and download links.
- Skill groups without invented proficiency scores.
- Clearly marked project and profile placeholders; no fake project destinations.
- Contact form validation that opens a prefilled email in the visitor’s email application. It does not send or store messages on a server.
- Copy-email control, active navigation state, reduced-motion support, and automatic footer year.

## Technologies used

- HTML5, CSS3, and vanilla JavaScript
- Font Awesome 6.5.2 via CDN
- Google Fonts (DM Sans and Space Grotesk) via CDN

The page has no framework, backend, API keys, or build step. The icon and font CDNs require an internet connection; the page structure and local assets remain in the project folder.

## Project folder structure

```text
rashid-hussain-portfolio/
├── index.html
├── README.md
└── assets/
    ├── passport-photo.jpg   (add your own file)
    └── resume.pdf           (add your own file)
```

The photo and CV are intentionally not included. Do not use the placeholders as substitutes for your own files.

## Run locally

1. Add your photo and CV using the filenames below, or leave them out while editing.
2. Open `index.html` in a modern browser, or open this folder in VS Code and use **Live Server** if installed.
3. Check all sections and form behavior at mobile and desktop widths.

The contact form’s `mailto:` behavior depends on an email application being configured on the visitor’s device.

## Add your profile photo

1. Use a photo you have permission to publish.
2. Copy it into the `assets` folder.
3. Name it exactly `passport-photo.jpg` (or update the image `src` in `index.html` to match your chosen filename).
4. Reload the page. If the file cannot be loaded, the page displays the initials fallback.

## Add your CV

1. Export your current CV as a PDF.
2. Copy it into the `assets` folder and name it exactly `resume.pdf`.
3. Test **View CV** and **Download CV** in the hero and Resume section.
4. Remove any personal details you do not want to publish before deploying.

## Create a GitHub repository

1. Sign in to GitHub and create a new **public** repository, for example `rashid-hussain-portfolio`. Do not initialize it with another README if you plan to push this existing folder.
2. Open a terminal in the `rashid-hussain-portfolio` folder.
3. Initialize Git and push the project (replace `YOUR-USERNAME` with your GitHub username):

```bash
git init
git add index.html README.md assets/
git commit -m "Create Rashid Hussain portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/rashid-hussain-portfolio.git
git push -u origin main
```

Keep the actual photo and CV in the repository only if you are comfortable making them publicly accessible.

## Deploy with Vercel

1. Push the project to GitHub.
2. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
3. Import the `rashid-hussain-portfolio` repository.
4. Leave the framework preset as **Other** and the build/output settings empty; this is a static HTML site.
5. Select **Deploy**. The project root should contain `index.html` and `assets/`.

## Deploy with Netlify

1. Push the project to GitHub.
2. In [Netlify](https://www.netlify.com/), choose **Add new site → Import an existing project** and connect the repository.
3. Set the publish directory to `.` (the project root). No build command is needed.
4. Deploy the site and confirm the published page can load the photo and CV assets.

## Final submission checklist

- [ ] Replace `assets/passport-photo.jpg` with your real photo and verify its alt text is appropriate.
- [ ] Add your actual CV as `assets/resume.pdf` and test both CV buttons.
- [ ] Replace every `[Update: ...]` prompt with accurate details or remove unused placeholders.
- [ ] Add only real project, GitHub, LinkedIn, certificate, and award links.
- [ ] Confirm semester, dates, coursework, and experience are accurate; do not imply unearned qualifications.
- [ ] Test menu, section links, email copy, contact form validation, and mailto behavior.
- [ ] Preview at phone, tablet, and desktop sizes and check keyboard navigation.
- [ ] Review the published site and ensure no private information is exposed.
