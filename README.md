# Swathi Duggineni — Portfolio

Personalized from [Gothsec/dark-minimal](https://github.com/Gothsec/dark-minimal), retaining its Montserrat typography, charcoal/purple palette, animated technology strip, letter-glitch canvas, skill accordions and responsive project grid. Original MIT license is in LICENSE.

Content comes from the supplied resume. Includes experience, education, certifications, GitHub, LinkedIn, email and a downloadable PDF. Project artwork is conceptual, not application screenshots. No project repository or live-demo URLs were supplied. The contact form opens an email draft in the visitor's email application; it does not send mail from a server. No Firebase or Formspree credentials are needed.

## Development

Node 24 and npm were used for validation. From this directory:

```sh
npm ci
ASTRO_TELEMETRY_DISABLED=1 npm run dev -- --host 0.0.0.0 --port 3000
```

```sh
ASTRO_TELEMETRY_DISABLED=1 npm run build
```

The build runs Astro's type checks and creates the static site in `dist/`. Deploy that directory to a static web host. The website has not been deployed to a public host.

## Editing

- `src/components/home.astro` — introduction and social links
- `src/React/SkillsList.tsx` — skill categories
- `src/components/projects.astro` — four project summaries
- `src/components/background.astro` — experience, education, certifications
- `src/components/contact.astro` — contact information and email draft
- `public/Swathi_Duggineni_Resume.pdf` — downloadable resume with phone number and CGPA removed

Keep the PDF and visible contact information in sync when updating the portfolio.
