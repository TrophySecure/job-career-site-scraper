[Job Career Site Scraper](https://apify.com/quandale_dingle/job-career-site-scraper?fpr=data)

# Job Career Page Scraper (50k+ Companies)

**Get verified job listings sourced directly from over 50k+ company career websites.**

Scrapes jobs posted on company career pages that use Applicant Tracking Systems (ATS), such as: Workday, Greenhouse, Lever, iCIMS, etc...

## Features

- Search by **Job Title**, **Keywords**, **Location**, or **Recency** (last 24h, 3 days, etc.).

## Output Format

JSON Object of the form:

- **Job Title**
- **Company Name**
- **Location** (City, State, Country)
- **Workplace Type** (Remote, Hybrid, Onsite)
- **Salary Range** (Min/Max)
- **Date Detected**
- **Direct Application URL** (Links to the company's ATS)
- **Full Description**

## 🛠 Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| **City** | String | **Required.** The city to search (e.g., `London`, `Austin`, `Remote`). |
| **Keywords** | String | Specific skills or industries (e.g., `Python`, `Healthcare`). |
| **Job Title** | String | Strict title matching (e.g., `Staff Engineer`). |
| **Date Posted** | Select | Filter by freshness (`1d`, `3d`, `7d`, `30d`). |
| **Max Results** | Integer | Limit the number of items (Default: 50). |

## Sample Output

```
{
  "title": "Senior Backend Engineer",
  "company": "Acme Corp",
  "location": "Remote (USA)",
  "date_posted": "2024-03-10T14:00:00.000Z",
  "apply_url": "https://careers.acmecorp.com/jobs/123",
  "description": "We are seeking a backend engineer to...",
  "is_remote": true,
  "salary_min": 160000,
  "salary_max": 210000
}
```