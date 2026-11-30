# Yujia Fan Academic Homepage Design

## Goal

Create a concise English academic homepage for Yujia Fan by adapting the original AcadHomepage repository. The first milestone is a locally running preview. GitHub forking and Pages publication happen only after the local version is reviewed.

## Foundation

- Preserve the original AcadHomepage Jekyll structure and visual language.
- Keep the repository history so the eventual GitHub repository can remain a fork of `RayeRen/acad-homepage.github.io`.
- Use the default responsive layout with a left author profile and a single scrolling content page.
- Remove unused template text, sample links, citation widgets, and sections.

## Author Profile

- Name: Yujia Fan
- Role: Ph.D. Student
- Affiliation: Southern University of Science and Technology
- Location: Shenzhen, China
- Email: `12431253@mail.sustech.edu.cn`
- GitHub: `yujia-fan`
- Avatar: a clearly replaceable local placeholder; the user will upload a real photo later.
- Do not show Google Scholar, CV, Academic Service, or other unavailable profiles.

## Page Sections

The navigation and body contain only these sections, in this order:

1. About Me
2. News
3. Publications
4. Honors and Awards
5. Education

### About Me

Use a short first-person introduction. Describe Yujia Fan as a Ph.D. student in the Department of Computer Science and Engineering at SUSTech, advised by Prof. Yepang Liu. State research interests conservatively as software engineering, software testing, reinforcement learning for software engineering, and AI-assisted GUI testing.

### News

Include concise entries for:

- November 2026: TOSEM paper accepted.
- October 2026: National Scholarship.
- June 2026: WebCQ received a clear accept at ASE 2026, with a 9.3% acceptance rate.

### Publications

List only the six publications in which Yujia Fan is an author. Bold `Yujia Fan` in every author list.

1. TOSEM 2026: *The State of RL4SE: A Task-Oriented Review of Research on Reinforcement Learning for Software Engineering.* Mark as accepted/to appear. Do not add a PDF or preprint link.
2. ASE 2026: *WebCQ: Cooperative Multi-Agent Deep Reinforcement Learning for Scalable Web GUI Testing.* Mark as to appear and include the existing public preprint link.
3. ICSME 2024: *Leveraging Large Vision-Language Model for Better Automatic Web GUI Testing.* Include the existing public PDF/preprint link.
4. ASE 2024: *Can Cooperative Multi-Agent Reinforcement Learning Boost Automatic Web Testing? An Exploratory Study.* Include the existing public PDF link.
5. JCST 2025: *HmTest: Automated Testing of HarmonyOS Apps via Model-Driven Navigation and Reinforcement Learning.* Link the venue page; do not invent a paper PDF link.
6. DSA 2023: *A Comprehensive Evaluation of Q-Learning Based Automatic Web GUI Testing.* Include the existing public PDF link.

Use the publication titles, author orders, venue information, and links from Yepang Liu's public homepage. Do not imply that the TOSEM manuscript is publicly available.

### Honors and Awards

- November 2026: Outstanding Graduate Student, Southern University of Science and Technology.
- October 2026: National Scholarship.

### Education

- 2024-present: Ph.D. student, Department of Computer Science and Engineering, Southern University of Science and Technology; advisor: Prof. Yepang Liu.
- 2021-2024: M.Sc., Department of Computer Science and Engineering, Southern University of Science and Technology; advisor: Prof. Yepang Liu.
- 2017-2021: B.Sc., College of Computer Science and Electronic Engineering, Hunan University.

## Explicit Omissions

- No Academic Service section.
- No CV link or CV section.
- No Google Scholar profile, citation badge, citation count, crawler, or related workflow.
- No invited talks, internships, projects, analytics, or unprovided social profiles in the first version.

## Local Validation

- Build the Jekyll site without errors.
- Run it locally and verify the homepage in a browser.
- Check desktop and narrow/mobile layouts.
- Verify navigation anchors, email, GitHub, advisor, affiliation, venue, and paper links.
- Search the rendered source and repository configuration for leftover sample identities, Lorem Ipsum text, sample Scholar IDs, and irrelevant template sections.

## Publication Boundary

Do not create, rename, or publish a GitHub repository during the local-preview milestone. The current GitHub CLI credential is invalid. After the user approves the local preview, reauthenticate, create the fork under `yujia-fan`, rename it to `yujia-fan.github.io`, push the reviewed changes, enable GitHub Pages, and verify the public URL.
