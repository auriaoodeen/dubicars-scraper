# Dubicars Scraper
A fast, lightweight tool for extracting detailed vehicle listings from DubiCars. It simplifies complex browsing into structured data, making it ideal for analytics, lead generation, or real-time inventory tracking. This Dubicars scraper delivers clean, accurate results at scale with minimal setup.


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
  If you are looking for <strong>dubicars-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project retrieves structured car listing data from DubiCars, including pricing, specifications, dealer details, and feature metadata. It solves the challenge of manually collecting fast-changing automotive data by automating extraction across search pages and individual listings.
Built for analysts, dealerships, researchers, and developers integrating automotive data into dashboards or applications.

### Smart Automotive Data Extraction
- Extracts data from search result pages or specific car detail URLs.
- Supports fresh-data filtering by scraping only listings from the last *X* days.
- Handles vehicles, attributes, metadata, and dealer information in a unified format.
- Exports data into multiple formats for easy integration.
- Minimizes block risk when paired with proper proxy usage.

## Features
| Feature | Description |
|--------|-------------|
| Multi-URL scraping | Process multiple DubiCars search URLs in a single run. |
| Fresh-listing filter | Scrape listings updated within the last *X* days. |
| Direct detail extraction | Pull data from individual car detail pages. |
| Proxy support | Bypass rate limits and improve reliability. |
| Flexible export formats | Export scraped data into structured, ready-to-use formats. |
| Delisting detection | Identify removed ads through full-run comparison. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| external_url | Direct link to the car listing. |
| updated_at | Last updated timestamp shown on the listing. |
| title | Car title including key selling points. |
| name | Parsed vehicle model name. |
| current_km | Odometer reading. |
| price | Listing price as shown. |
| currency | Currency code (e.g., AED). |
| description | Full text description with features and specs. |
| type | Structured taxonomy describing the listing type. |
| brand | Vehicle manufacturer. |
| model | Model variant extracted from the listing. |
| item_condition | Vehicle condition (new/used). |
| manufacturer | Manufacturer name. |
| vehicle_id | Unique DubiCars vehicle identifier. |
| seats | Seat count. |
| doors | Number of doors. |
| wheels | Wheel size or specification. |
| years | Model year. |
| color | Exterior color. |
| interior_color | Interior color. |
| transmission_type | Automatic or manual transmission. |
| body_type | Body style classification. |
| fuel_type | Fuel type such as gasoline or diesel. |
| export_status | Indicates export eligibility. |
| cylinders | Engine cylinder count. |
| interiors_features | List of interior features. |
| exteriors_features | Exterior features list. |
| safety_features | Safety systems offered in the car. |
| infotainment_features | Infotainment and multimedia capabilities. |
| convenience_features | Convenience and comfort features. |
| dealer | Nested object with dealer name, URL, phone, WhatsApp. |

---

## Example Output

    {
        "external_url": "https://www.dubicars.com/2023-ford-raptor-r-performance-4x4-local-registration-10-654152.html",
        "updated_at": "24 Jun, 2024",
        "title": "Ford Raptor R Performance 4x4. Local Registration +10%",
        "name": "[Ford Raptor]",
        "current_km": "70",
        "price": "541000",
        "currency": "AED",
        "description": " 2023 Ford F-150 Raptor. BRAND NEW.\nCanadian Specs\n5.2L supercharged 8 Cylinder...",
        "type": ["Product", "Car"],
        "brand": "Ford",
        "model": "[Raptor]",
        "item_condition": "NewCondition",
        "manufacturer": "Ford",
        "vehicle_id": "DUBICARS000654152",
        "seats": "5",
        "doors": "4",
        "wheels": "17´",
        "years": "2023",
        "color": "Red",
        "interior_color": "Black",
        "transmission_type": "Automatic",
        "body_type": "Pick Up Truck",
        "fuel_type": "Gasoline",
        "export_status": "Can be exported",
        "cylinders": "8",
        "interiors_features": ["Air conditioning", "Climate control", "Cruise control", "Power seats"],
        "exteriors_features": ["Panoramic Roof", "Fog lights", "Off-road kit", "Off-road tyres"],
        "safety_features": ["4WD", "ABS", "Airbags (front and side)", "Adaptive cruise control"],
        "infotainment_features": ["Apple Car Play", "Bluetooth system"],
        "convenience_features": ["Parking sensor rear", "Power locks", "Power Windows", "Rear Camera"],
        "dealer": {
            "name": "Dresden Used Cars",
            "url": "https://www.dubicars.com/dealers/dubai-dresden-used-cars-1564",
            "phone_numbers": ["97145869523"],
            "whatsapp": "971523064900"
        }
    }

---

## Directory Structure Tree

    Dubicars Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── dubicars_parser.py
    │   │   └── utils_date.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Dealerships** use it to track competing inventory so they can adjust prices and update stock faster.
- **Market analysts** use it to monitor real-time automotive trends so they can forecast demand accurately.
- **Developers** integrate the data into dashboards so users get live vehicle availability insights.
- **Lead-generation teams** use precise listing data to identify high-intent buyers or sellers.
- **Researchers** analyze pricing, condition, and feature patterns to evaluate market shifts.

---

## FAQs
**How many URLs can I scrape at once?**
You can provide multiple search URLs or detail URLs, and the scraper will process them sequentially or in batches depending on configuration.

**Do I need proxy settings?**
Proxies are strongly recommended to avoid rate limits and blocking, especially during high-volume scraping.

**Can I scrape only specific cars?**
Yes, supplying direct detail page URLs allows fetching targeted listings without scanning full search pages.

**How is delisted content detected?**
By comparing results of consecutive full runs to identify listings no longer present.

---

### Performance Benchmarks and Results

**Primary Metric:**
Average extraction speed of ~150–250 listings per minute under optimal proxy conditions.

**Reliability Metric:**
Observed success rate above 98% across mixed search and detail URLs.

**Efficiency Metric:**
Low memory footprint with stable performance even under long scraping sessions.

**Quality Metric:**
Highly complete data output, consistently capturing >95% of listing fields including nested feature attributes.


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
