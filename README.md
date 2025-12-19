# Xueqiu User Posts Scraper
> A powerful data extraction tool for collecting in-depth user posts and engagement data from Xueqiu, China’s leading financial social network.
> It helps analysts and researchers turn real investor discussions into structured datasets for sentiment, trend, and market behavior analysis.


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
  If you are looking for <strong>xueqiu-user-posts-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed post data from Xueqiu user profiles, focusing on investment-related discussions, engagement metrics, and financial context.
It solves the challenge of manually collecting large-scale investor sentiment data and is built for analysts, researchers, and quantitative teams working with Chinese market insights.

### Financial Social Media Intelligence
- Targets individual Xueqiu user timelines with configurable limits
- Captures rich engagement, metadata, and financial references
- Designed for scalable, repeatable data collection
- Supports downstream analytics such as sentiment and correlation studies

## Features
| Feature | Description |
|----------|-------------|
| User Profile Targeting | Scrape posts from specific Xueqiu user profiles. |
| Rich Post Metadata | Extracts titles, full text, timestamps, and post types. |
| Engagement Metrics | Collects likes, favorites, comments, and repost counts. |
| Financial Context Mapping | Identifies referenced stocks and symbols. |
| Scalable Collection | Handles multiple profiles with configurable limits. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique post identifier. |
| user_id | Author identifier for behavioral analysis. |
| title | Post headline or subject. |
| text | Full post content. |
| created_at | Publication timestamp. |
| like_count | Number of likes received. |
| fav_count | Bookmark or favorite count. |
| retweet_count | Repost or share count. |
| reply_count | Number of replies or comments. |
| stock_list | Referenced financial symbols. |
| meta_keywords | Contextual and analytical metadata. |

---
## Example Output

    [
          {
            "id": 345575898,
            "user_id": 1821992043,
            "title": "股息为盾，成长为矛",
            "created_at": 1754361591000,
            "like_count": 370,
            "fav_count": 190,
            "retweet_count": 30,
            "reply_count": 356,
            "stock_list": [
                  { "symbol": "BK2049", "type": "35" },
                  { "symbol": "BK2415", "type": "35" }
            ],
            "text": "最近市场上关于红利股和成长股之间的讨论非常激烈..."
          }
        ]

---
## Directory Structure Tree

    Xueqiu User Posts Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── profile_collector.py
    │   │   └── post_parser.py
    │   ├── utils/
    │   │   └── time_utils.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Financial analysts** use it to study investor sentiment, so they can anticipate market trends.
- **Quantitative teams** use it to enrich trading models, so they can incorporate social signals.
- **Academic researchers** use it to analyze behavioral finance patterns, so they can publish data-driven insights.
- **Market intelligence teams** use it to track influential investors, so they can monitor opinion leaders.

---
## FAQs
**Does this scraper work with private profiles?**
Only publicly accessible profiles are supported. Private or restricted profiles may return incomplete data.

**How many posts can be collected per user?**
The limit is configurable, allowing control over data volume and collection depth.

**Is the extracted data suitable for sentiment analysis?**
Yes, the full text and engagement metrics are structured for NLP and sentiment pipelines.

**Can this handle multiple users in one run?**
Yes, multiple profile URLs can be processed in a single execution.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed of 20–30 posts per minute per profile under standard conditions.

**Reliability Metric:** Stable collection with a success rate above 98% for public profiles.

**Efficiency Metric:** Low overhead processing with structured JSON output optimized for analytics workflows.

**Quality Metric:** High data completeness, capturing text, engagement, and financial references in a single dataset.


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
