# BrandPulse AI – Project Website #

The official website for **BrandPulse AI**, our final-year research project at the Sri Lanka Institute of Information Technology (SLIIT): a multilingual brand reputation management system for the banking domain that analyses customer feedback in **Sinhala, English and code-mixed text**.

**Live site:** [azmarahrizvi.github.io/BrandPulseAI-Website](https://azmarahrizvi.github.io/BrandPulseAI-Website/)
---

## What the website covers ##

| Section | What you'll find |
| --- | --- |
| **Home** | Project overview: understanding customer sentiment across languages, in real time |
| **Project Domain** | Literature survey, research gaps, the research problem, objectives, methodology and the technologies used |
| **Milestones** | Project timeline from the proposal (July 2024) to the final viva (May 2025) |
| **Documents** | Project charter, proposal, research paper, final thesis, checklists and research logbook |
| **Presentations** | Proposal, Progress I (50%), Progress II (90%) and final presentations |
| **About Us** | The research team and supervisors |
| **Contact** | How to get in touch with the team |

## About the research

Banks in Sri Lanka receive customer feedback on social media, app stores and forums in Sinhala, English and Singlish, often mixed in one sentence. Most sentiment tools are built for English and generic data, can't explain their predictions, and miss banking-specific issues such as loan rejections, OTP failures or ATM errors.

BrandPulse AI addresses this with four connected components:

1. **Keyword extraction:** scrapes content from brand URLs (Selenium, BeautifulSoup) and uses a fine-tuned KeyBERT-based model to find high-impact banking keywords.
2. **Data collection and preprocessing:** uses those keywords to gather more customer feedback, then applies language detection, transliteration of Singlish and segmentation into reviews.
3. **Aspect classification and sentiment analysis:** sorts each review into one of five banking aspects (Customer Support, Digital Banking, Loans and Credit, Transactions and Payments, Trust and Security), then predicts sentiment with a confidence score.
4. **Explainable AI:** uses SHAP (English) and LIME (Sinhala and code-mixed) to highlight the words behind each prediction, shown on an analyst dashboard.

The research resulted in two peer-reviewed papers (IEEE ICAC 2025 and ICCCNT 2025), was presented at NBQSA 2025 and SLASSCOM 2025, and was a Top 10 finalist at Cisco Technopreneur 2025.

## Built with

- **HTML5, CSS3 and vanilla JavaScript.** Sections are loaded dynamically from separate HTML files.
- **[AOS](https://michalsnik.github.io/aos/)** for scroll animations.
- **[Font Awesome](https://fontawesome.com/)** for icons.
- A responsive layout with a mobile navigation menu and a sticky header.

## Project structure

```
BrandPulseAI-Website/
├── index.html          Main page and navigation
├── script.js           Loads each section, mobile menu, sticky nav
├── css/
│   └── style.css       All styles
├── sections/           One HTML file per section
│   ├── hero.html
│   ├── project_domain.html
│   ├── milestones.html
│   ├── documents.html
│   ├── presentations.html
│   ├── subSection.html
│   ├── about.html
│   └── contact.html
└── assets/
    ├── images/         Team photos, diagrams and document previews
    └── icons/          LinkedIn, Google Scholar and email icons
```

## Run it locally

The sections are loaded with `fetch()`, so opening `index.html` directly from your file explorer won't work. Run a small local server instead:

```bash
git clone https://github.com/AzmarahRizvi/BrandPulseAI-Website.git
cd BrandPulseAI-Website
python -m http.server 8000
```

Then open http://localhost:8000.

You can also use the **Live Server** extension in VS Code.

## Team

**Supervisors:** Dr. Lakmini Abeywardhana (Supervisor), Dr. Dharshana Kasthurirathna (Co-Supervisor)

| Member | Research component |
| --- | --- |
| **Azmarah Rizvi** | Keyword extraction (built this website) |
| Thamindu Navojith | Data collection and aspect classification |
| Udeshani Senevirathna | Sentiment analysis |
| Nipuna Adhikari | Explainable AI and reporting |

B.Sc. (Hons) in Information Technology, specialising in Data Science, SLIIT, 2024–2025.
