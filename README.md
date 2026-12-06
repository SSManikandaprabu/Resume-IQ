# ResumeIQ

An ATS resume analyzer that runs entirely in your browser. Paste your resume and a job description to get a match score, missing keywords, and specific fixes. No backend, no sign-up, no data leaves your device.

**Live demo:** https://YOUR-USERNAME.github.io/resumeiq/

![ResumeIQ screenshot](screenshot.png)

## Features

- ATS match score from 0 to 100 with a visual breakdown
- Matched and missing keywords pulled from the job description
- TF-IDF cosine similarity between resume and job description
- Checks for standard sections: education, experience, skills, projects, contact
- Detects measurable results (numbers, percentages) in your bullets
- Length check and actionable tips
- Light and dark mode, responsive, keyboard accessible
- Private: all processing happens client-side

## How the score works

| Component | Weight |
|---|---|
| Keyword coverage (top job description terms found in resume) | 45% |
| TF-IDF cosine similarity | 25% |
| Standard resume sections | 15% |
| Measurable results | 10% |
| Length (200 to 900 words) | 5% |

## Run locally

```bash
git clone https://github.com/YOUR-USERNAME/resumeiq.git
cd resumeiq
# open index.html in any browser
```

## Deploy on GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings > Pages**.
3. Set source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your site goes live at `https://YOUR-USERNAME.github.io/resumeiq/`.

## Tech stack

HTML, CSS, vanilla JavaScript. No dependencies.

## Roadmap

- [ ] PDF resume upload with client-side parsing (pdf.js)
- [ ] Synonym matching (e.g. "ML" and "machine learning")
- [ ] Export report as PDF
- [ ] Role-specific keyword packs (frontend, data, backend)

## Limitations

The score is a heuristic estimate, not the output of any real employer's ATS. Use it as guidance, and only add keywords for skills you actually have.

## License

MIT

## Author

Built by Mani. Contributions and suggestions welcome via issues and pull requests.
