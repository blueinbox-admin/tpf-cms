# TPF Student Interviews

Standalone Student of the Month interview website. It shares TPF's domain name with the main site, but has its own repository, content and deployment process.

- Public site: https://interviews.podcastfellowship.org
- Editor: https://app.pagescms.org/blueinbox-admin/tpf-cms/main
- Repository: https://github.com/blueinbox-admin/tpf-cms
- Hosting dashboard: https://app.netlify.com/projects/calm-rabanadas-9e29f4
- Editor guide: https://docs.google.com/document/d/1-cZqTSXg_3bZ-z0T1zrDsrzvBPq5nZrvjNUr1HDpFow/edit

## Publishing

Pages CMS presents a form for the name, portrait, date, bio, excerpt, questions and answers, and optional Vimeo video. Saving commits the content to main. Netlify runs the Astro build and publishes automatically, usually within 30–60 seconds. Saving equals publishing.

Dated interviews appear newest first; older interviews are available through archive pages. To share one interview, open the public site, select “Read interview →”, and copy the browser address.

## Onboarding and offboarding

David or a designated repository administrator records whether each new team member needs source review, content publishing, repository administration, or no access. Collect their GitHub username and confirmed invitation address. Read permits source review; approved publishers need Write; Admin requires a separate repository-management responsibility. Public visibility alone does not grant editing rights.

Confirm the invitation was accepted and that the person can open this project in Pages CMS with the intended permissions. Record the role, date, verifier and result. Routine editors do not need hosting or DNS administration. On departure, remove repository/org access and pending invitations as appropriate, plus any separately granted provider access, and verify removal.

## Files and development

- `.pages.yml`: CMS form configuration.
- `src/content/interviews/`: interview Markdown files.
- `public/images/interviews/`: uploaded portraits.
- `src/pages/` and `src/components/`: website routes and templates.
- `netlify.toml`: build command and published directory.

Run `npm install`, then `npm run dev` for local development. `npm run build` creates `dist/`; `npm run preview` serves that build locally. The main TPF application is maintained and deployed separately.
