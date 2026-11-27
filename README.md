![ResumeSignal — animated check flow from resume and job description through keyword matching to a 0–100 score](./soc-banner.svg)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=22&amp;pause=1000&amp;color=00E676&amp;center=true&amp;vCenter=true&amp;width=800&amp;lines=ResumeSignal;Fair+ATS+Resume+Checker;Transparent+0%E2%80%93100+Score;No+Sign-up+%E2%80%A2+No+Storage;Browser-Only" alt="Typing: ResumeSignal, Fair ATS Resume Checker, Transparent 0–100 Score, No Sign-up, No Storage" />
</p>

<p align="center">
  <a href="https://dsouzaglen.github.io/resume-ats-checker/"><img src="https://img.shields.io/badge/Live_Demo-263B62?style=for-the-badge" alt="Open the live demo" /></a>
  <a href="https://linkedin.com/in/glen-jude-dsouza-24b968255"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="Connect on LinkedIn" /></a>
  <a href="mailto:dglen3265@gmail.com"><img src="https://img.shields.io/badge/Email-B33A32?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Glen" /></a>
</p>

![Animated SOC divider](./soc-divider.svg)

## About

**ResumeSignal** is a fair, privacy-first ATS resume checker with keyword matching and actionable feedback. It compares a resume against a job description and gives a transparent **0–100 score** — showing exactly how the score is built, instead of a black-box number that exists to sell a product.

- **Live demo:** https://dsouzaglen.github.io/resume-ats-checker/

[![Open the live demo — ResumeSignal, fair ATS resume checker](./visit-demo.svg)](https://dsouzaglen.github.io/resume-ats-checker/)
- **Stack:** a single `index.html` — no build step, no backend, no database
- **Privacy:** no sign-up, no resume storage — everything is processed in your browser

> A practical checker, not a hiring guarantee. Final decisions belong to people.

<!-- The banner above is animated with lightweight SMIL. Nothing on this page is conveyed by motion alone — every label in the animation is also written out in text below. -->

![Animated SOC divider](./soc-divider.svg)

## Highlights

| Feature | What it does |
| --- | --- |
| Transparent 0–100 score | Score is capped to **12–98** and built from four published parts — no hidden weighting |
| Keyword matching | Extracts up to **24 terms** from the job description: **34 multi-word phrases** plus tech-pattern tokens |
| Smart aliases | Recognizes related terms with partial credit — alias **0.72**, stem match **0.82** (e.g. SIEM ↔ Splunk / Sentinel / QRadar / Wazuh, SOC, EDR / XDR) |
| File upload | Drag-and-drop **PDF, DOCX, TXT or MD** — PDF via pdf.js, DOCX via Mammoth — or paste text directly |
| Essentials check | Contact details (email, phone, LinkedIn, location) and **5 sections** — experience, education, skills, summary, projects |
| Evidence check | **30 action verbs** (Analyzed, Built, Improved, Resolved…) and measurable-evidence detection — numbers, %, counts |
| Actionable output | Score ring, 4-part breakdown bars, matched / missing keyword chips, top **5 priorities** and top **5 strengths** |
| Built-in SOC sample | **"Try SOC sample"** loads a SOC resume and a Junior SOC Analyst job description to try instantly |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./thumb-keyword-match.svg" width="100%" alt="Keyword Match — up to 24 terms, 34 phrases, alias credit 0.72, stem 0.82" /><br />
      <strong>Keyword Match</strong> · up to 24 terms · 34 phrases
    </td>
    <td width="50%" valign="top">
      <img src="./thumb-score.svg" width="100%" alt="Transparent 0-100 Score — weights 35, 25, 25, 15, capped 12-98" /><br />
      <strong>Transparent 0–100 Score</strong> · 35 / 25 / 25 / 15
    </td>
  </tr>
</table>

## How the score is built

| Part | Weight | What it measures |
| --- | --- | --- |
| Role alignment | **35%** | Important job terms, related skills, repeated requirements |
| Resume essentials | **25%** | Contact details, standard sections, clear career information |
| Evidence & impact | **25%** | Action verbs, measurable results, concrete accomplishment statements |
| Readability | **15%** | Useful length, concise bullets, ATS-friendly text structure |

Score bands: **85+** Excellent match · **70+** Strong match · **55+** Promising · below 55 Needs work.

## Tech stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![pdf.js](https://img.shields.io/badge/pdf.js-FF6F61)
![Mammoth](https://img.shields.io/badge/Mammoth-DOCX-00A0E3)

![Animated SOC divider](./soc-divider.svg)

## Run locally

1. Download or clone the repository.
2. Open `index.html` in a modern web browser — no build step, no server needed.

```text
resume-ats-checker/
└── index.html        # The whole app: UI, styling, and scoring logic
```

## How to use it

1. Drop a resume file (**PDF, DOCX, TXT, MD**) or paste the resume text.
2. Paste the job description.
3. Check the score, the four-part breakdown, and the matched / missing keywords.
4. Work through the top 5 priorities — each one names the exact fix.

> Only add skills you genuinely have. Strong evidence beats keyword stuffing.

![Animated SOC divider](./soc-divider.svg)

<details>
<summary><strong>📊 GitHub activity</strong></summary>

![Glen's GitHub stats](https://github-readme-stats.shion.dev/api?username=dsouzaglen&theme=dark&hide_border=true&include_all_commits=true)

![Glen's contribution streak](https://streak-stats.demolab.com/?user=dsouzaglen&theme=dark&hide_border=true)

![Languages in Glen's public repositories](https://github-readme-stats.shion.dev/api/top-langs/?username=dsouzaglen&theme=dark&hide_border=true&layout=compact)

</details>

## License

No license file is present in this repository. All rights are reserved unless a license is added.
