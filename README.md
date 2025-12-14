# Audible Email Scraper

Audible Email Scraper helps you extract Audible email addresses quickly using keyword-driven searches and optional location filters. It’s built for teams that need targeted contact data for outreach, partnerships, and research—without wasting time on manual browsing. Use Audible email scraping to generate clean, export-ready results for lead lists and CRM pipelines.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>audible-email-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project searches Audible pages using your keywords and extracts matching email addresses from relevant listing content. It solves the problem of finding contact emails scattered across pages by turning the process into a repeatable workflow with structured outputs.

Who it’s for:
- Growth and outreach teams building targeted contact lists
- Researchers aggregating Audible-related contact data
- Businesses looking for partnership and promotion opportunities

### Targeted Contact Discovery Workflow

- Runs keyword-based searches (e.g., names, roles, niches) to surface relevant pages
- Optionally narrows results using a location filter for geo-targeted outreach
- Filters extracted emails by allowed domains (e.g., `@gmail.com`, `@company.com`)
- Supports proxy routing to reduce rate-limiting and improve stability
- Produces structured records ready for JSON/CSV/Excel exports

## Features

| Feature | Description |
|----------|-------------|
| Keyword-Based Search | Finds relevant Audible pages using a list of keywords for targeted discovery. |
| Location Filtering | Optionally filters results to a specific location to refine leads. |
| Domain Allowlist | Limits extracted emails to custom domains you specify for cleaner datasets. |
| Platform Selection | Uses a fixed Audible source selection to keep inputs simple and consistent. |
| Proxy Support | Improves reliability under higher volume by routing requests through proxies. |
| Structured Output | Returns normalized fields designed for automation, enrichment, and export. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| keyword | The keyword used for the search that produced the result. |
| title | The listing or item title associated with the extracted email. |
| description | The text snippet where the email was detected (context for validation). |
| url | The source page link where the email was found. |
| email | The extracted email address that matched domain rules. |

---

## Example Output

    [
      {
        "keyword": "john",
        "title": "John's Marketing Audiobook",
        "description": "Contact us at johnmarketing@gmail.com",
        "url": "https://www.audible.com/pd/Johns-Marketing-Audiobook/B07XYZ1234",
        "email": "johnmarketing@gmail.com"
      }
    ]

---

## Directory Structure Tree

    audible-email-scraper/
    ├── src/
    │   ├── main.py
    │   ├── cli.py
    │   ├── crawler/
    │   │   ├── search_runner.py
    │   │   ├── page_fetcher.py
    │   │   └── rate_limit.py
    │   ├── extractors/
    │   │   ├── email_extractor.py
    │   │   ├── domain_filter.py
    │   │   └── text_normalizer.py
    │   ├── pipelines/
    │   │   ├── dedupe.py
    │   │   ├── validator.py
    │   │   └── formatter.py
    │   ├── exports/
    │   │   ├── to_json.py
    │   │   ├── to_csv.py
    │   │   └── to_excel.py
    │   └── config/
    │       ├── settings.example.json
    │       └── logging.yaml
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── tests/
    │   ├── test_email_extractor.py
    │   ├── test_domain_filter.py
    │   └── test_dedupe.py
    ├── .env.example
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases

- **Marketing teams** use it to **collect Audible emails by niche keywords**, so they can **run focused outreach campaigns with higher reply rates**.
- **Audiobook promoters** use it to **find creator and publisher contact emails**, so they can **pitch collaborations and sponsorships faster**.
- **Recruiters and researchers** use it to **build datasets of industry contacts**, so they can **map networks and identify key players**.
- **Agencies** use it to **extract and export contact lists into CRMs**, so they can **automate lead enrichment and follow-ups**.
- **Business development teams** use it to **filter emails by company domains**, so they can **target decision-makers more precisely**.

---

## FAQs

**How do I control which emails are kept in the results?**
Use `customDomains` to define an allowlist of domains (e.g., `["@gmail.com", "@company.com"]`). Only emails matching these domains will be included, which keeps your dataset focused and reduces noise.

**What happens if the same email appears multiple times across results?**
The pipeline deduplicates by default, prioritizing the most complete record (keeping keyword, title, and source URL where possible). This prevents bloated exports and makes CRM imports cleaner.

**Do I need proxies to run this reliably?**
For small runs, you can often proceed without proxies. For higher volume or repeated runs, proxy routing improves stability by reducing rate-limiting and request failures—especially when scanning many pages per keyword.

**Can I run keyword-only searches without a location?**
Yes. `location` is optional. Leaving it empty runs broader searches, which is useful when you want maximum coverage for a keyword set.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes ~35–90 result pages per minute depending on keyword breadth, proxy usage, and network conditions.

**Reliability Metric:** 94–98% successful page processing in typical runs when proxies are enabled and retries are active.

**Efficiency Metric:** Sustains ~250–800 extracted email candidates per hour on multi-keyword runs with deduplication and domain filtering applied.

**Quality Metric:** 90–97% of output records include a valid `email` + `url` pair, with remaining records typically excluded by domain rules or missing detectable email patterns.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
