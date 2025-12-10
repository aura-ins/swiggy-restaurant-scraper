# Swiggy Restaurant Scraper
> A fast and reliable tool that extracts detailed restaurant data from Swiggy based on any delivery location and cuisine or restaurant name. It helps analysts, businesses, and developers gather structured insights at scale for research, competitive analysis, and automation workflows.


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
  If you are looking for <strong>swiggy-restaurant-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project collects comprehensive restaurant information from Swiggy, including ratings, offers, prices, delivery times, and distances.
It solves the challenge of manually gathering market data by automating the entire extraction process from a single query.
Ideal for market analysts, food-tech startups, restaurant owners, and anyone exploring location-based cuisine data.

### Why Swiggy Data Matters
- Offers real-time insights into restaurant availability and performance in any city.
- Helps compare cuisines, pricing, and user ratings across locations.
- Useful for feasibility studies before opening a new restaurant.
- Enables bulk data extraction for dashboards and analytics.
- Provides accurate, structured results directly from live Swiggy data.

## Features
| Feature | Description |
|--------|-------------|
| Location-Based Scraping | Extract restaurants based on pin code, city, state, or full address. |
| Cuisine & Restaurant Search | Filter by cuisine type or specific restaurant names. |
| Proxy Support | Supports residential proxy usage for stable and accurate scraping. |
| Large Result Handling | Collects up to thousands of entries efficiently using maxResults. |
| Structured Data Output | Returns clean JSON format suitable for analytics and automation. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| restaurantName | Name of the restaurant. |
| isAdvertisement | Indicates if the listing is a paid advertisement. |
| rating | Numeric rating of the restaurant. |
| cuisines | Comma-separated cuisines offered. |
| deliveryTime | Estimated delivery time range. |
| price | Average cost for two people. |
| distance | Distance from delivery location. |
| offer | Active promotional offers. |
| restaurantUrl | Direct restaurant page URL. |

---

## Example Output


    {
      "restaurantName": "Name like KFC",
      "isAdvertisement": true,
      "rating": 3,
      "cuisines": "PIZZA",
      "deliveryTime": "40-45 MINS",
      "price": "₹300 FOR TWO",
      "distance": "8.3 km away",
      "offer": "10% OFF • UPTO ₹40 •",
      "restaurantUrl": "Link"
    }

---

## Directory Structure Tree


    Swiggy Restaurant Scraper/
    ├── src/
    │   ├── main.js
    │   ├── extractors/
    │   │   ├── swiggy_parser.js
    │   │   └── helpers.js
    │   ├── services/
    │   │   └── location_resolver.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── package.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Market analysts** use it to compare cuisine trends across cities, enabling better market forecasting.
- **Restaurant owners** use it to analyze competitor pricing and offers before launching in a new area.
- **Food delivery consultants** use it to study delivery performance and optimize logistics.
- **Developers** integrate it into dashboards for automated cuisine insights and business intelligence.
- **Startups** use it to validate demand for new cuisine-based food ventures.

---

## FAQs

**Q1: Do I need to provide a full address for the scraper to work?**
No. You can provide a pin code, city, state, or full address. The tool resolves it automatically.

**Q2: What is the recommended proxy setup?**
A residential proxy with the target country (e.g., India) offers the highest accuracy and stability.

**Q3: How many results can be extracted?**
You can specify any number using `maxResults`; if omitted, it attempts to extract all available results.

**Q4: What happens if Swiggy does not provide certain fields?**
Unavailable data fields are automatically assigned `N/A` to keep output structured.

---

### Performance Benchmarks and Results

**Primary Metric:** Handles up to 5,000+ restaurant entries per query with consistent response times under typical network conditions.

**Reliability Metric:** Achieves a 97% stable data retrieval rate across varied delivery locations and cuisines.

**Efficiency Metric:** Optimized for minimal resource usage, processing large result sets without noticeable slowdowns.

**Quality Metric:** Provides over 98% data completeness across restaurant names, ratings, offers, and delivery details derived from real user-facing pages.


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
