# FreeJobAlert Scraper: export to CSV or JSON with Python, Node.js or curl

FreeJobAlert scraper for India's government job notifications: recruiting board and organization, post, number of posts, qualification, advertisement number, post date and last date, state, city and pay when the notice states it. Pick bank, railway, SSC, UPSC, defence, medical or state sections.

This repository has ready scripts for the [FreeJobAlert Scraper: India Government Job Notifications](https://apify.com/v0iddo/freejobalert-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/freejobalert-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "sections": [
    "Banks",
    "Railways"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `sections` | array | Sections of FreeJobAlert's Latest Notifications: Banks, Other Govt Finance, UPSC, SSC, Other All India, All India Fellow, Defence, Railways, Medical Jobs or... |
| `allSections` | boolean | Read all 44 sections, whatever Sections holds. |
| `pageUrls` | array | Optional FreeJobAlert topic pages, by name or link: bank-jobs, railway-jobs, teaching-faculty-jobs, engineering-jobs, police-defence-jobs, government-jobs or... |
| `keywords` | array | Optional words such as SBI, Clerk, Constable, Teacher or Nursing, matched on the board, the post, the notice title, the qualification and the advertisement n... |
| `qualifications` | array | Optional: only notices asking one of these, as FreeJobAlert writes them, such as 10TH, 12TH, ITI, Diploma, Graduate, B.Tech, MBBS or Nursing. |
| `openOnly` | boolean | Skip notices whose last date is past (India time). |
| `postedWithinDays` | integer | Optional. Only notices posted in the last N days. |
| `includeDetails` | boolean | Adds the organization's full name and website, city, state and postcode of the office, pay from and to, employment type and a short summary, one more request... |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input, or with the same Feed name, already returned, so a scheduled run gives each new row once, with isNew true... |
| `feedName` | string | Optional, with Only new results: a name for the list of rows already returned. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "noticeId": "3094354",
  "title": "LIC HFL Junior Assistant Online Form 2026 (16 Vacancy)",
  "board": "LIC HFL",
  "organization": "LIC Housing Finance Ltd.",
  "postName": "Junior Assistant",
  "vacancies": 16,
  "qualification": "Graduate",
  "qualifications": [
    "Graduate"
  ],
  "advtNo": null,
  "postDate": "2026-12-26",
  "lastDate": "2027-01-10",
  "lastDateText": "10-01-2027",
  "isOpen": true,
  "section": "Banks",
  "sections": [
    "Banks"
  ],
  "state": null,
  "officialWebsite": "https://www.lichousing.com",
  "city": "Mumbai",
  "region": "Maharashtra",
  "postalCode": "400005",
  "employmentType": null,
  "salaryText": "INR 39,163 to 41,963 per month",
  "salaryMin": 39163,
  "salaryMax": 41963,
  "salaryCurrency": "INR",
  "salaryPeriod": "month",
  "validThrough": "2027-01-10",
  "publishedAt": "2026-12-26T16:08:51+05:30",
  "summary": "LIC Housing Finance Ltd. (LIC HFL) has published the Recruitment 2026 notification for 16 Junior Assistant posts. The online application window will close on 10 January 2027. Interested candidates can submit their applications through the official website, lichousing.com.",
  "url": "https://www.freejobalert.com/articles/lic-hfl-junior-assistant-recruitment-2026-3094354",
  "listPage": "https://www.freejobalert.com/latest-notifications/",
  "searchKeyword": null,
  "scrapedAt": "2026-12-27T02:41:41Z",
  "isNew": null,
  "firstSeenAt": null
}
```

Fields: `noticeId`, `title`, `board`, `organization`, `postName`, `vacancies`, `qualification`, `qualifications`, `advtNo`, `postDate`, `lastDate`, `lastDateText`, `isOpen`, `section`, `sections`, `state`, `officialWebsite`, `city`, `region`, `postalCode`, `employmentType`, `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `validThrough`, `publishedAt`, `summary`, `url`, `listPage`, `searchKeyword`, `scrapedAt`, `isNew`, `firstSeenAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/freejobalert-scraper').call({"sections": ["Banks", "Railways"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~freejobalert-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"sections": ["Banks", "Railways"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$2.00 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
