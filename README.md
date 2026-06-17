[Facebook Page Details Scraper By URL   Cookieless](https://apify.com/patient_discovery/facebook-page-details-scraper-by-url---cookieless?fpr=data)

# **Facebook Page Details Scraper - No Login Required**

## **What does this scraper do?**

This actor extracts detailed information from any public Facebook page.

Enter a Facebook page URL, run the actor, and receive structured business data including follower counts, contact details, categories, and verification status.

No Facebook login, no cookies, no session handling required.

Cookieless architecture ensures stable, risk-free, and scalable automation.

## **Why scrape Facebook page details?**

Facebook pages contain valuable business intelligence and social proof metrics. This helps sales teams, marketers, and analysts to:

- Build targeted B2B lead lists
- Extract verified business contact information
- Analyze competitor follower counts and ratings
- Enrich CRM systems with social proof data
- Identify high-value prospects by category
- Monitor brand positioning within specific industries
- Gather structured business intelligence at scale

Its cookieless design fits scalable data pipelines without needing Facebook accounts.

## **How much will scraping cost?**

The pricing for this actor is **$2.50 per 1,000 scraped results**. Refer to the pricing page.

Because this actor does not require login or session management, it reduces operational complexity and lowers the risk associated with account-based scraping. This predictable architecture keeps your data pipelines highly stable.

## **How to use the scraper**

Here is a **step-by-step guide**:

**Step 1: Open the actor:** Go to your Apify Console and open the scraper.

**Step 2: Enter your input parameters:** In the input field, enter the full Facebook page URL (e.g., `https://www.facebook.com/yourcompany`).

**Step 3: Start the run:** Click Start to begin scraping. The actor will extract detailed public information from the specified page.

**Step 4: Export or integrate:** Once complete, download the dataset in JSON, CSV, or connect it via API to your CRM, analytics platform, or marketing automation system.

## **Input parameters**

Below are the configuration options you can use to control the scraper.

**Input example**

```
{
  "pageUrl": "https://www.facebook.com/techcorpsolutions"
}
```

| Field | Type | Description |
| --- | --- | --- |
| pageUrl | String | Full Facebook page URL to extract |

## **What data does this scraper extract?**

**Formats**: JSON, CSV, Excel

**Each extracted page record includes:**

- `name` - Page display name
- `page_id` - Unique Facebook page identifier
- `url` - Full page URL
- `followers` - Total follower count
- `verified` - Verification status
- `categories` - Business category classifications
- `website` - Associated website URL
- `phone` - Contact phone number
- `email` - Contact email address
- `address` - Physical business address
- `rating` - Page rating score
- `image` - Profile image URL
- `cover_image` - Cover photo URL
- `intro` - Page introduction text
- `services` - Listed services
- `price_range` - Price range indicator
- `other_accounts` - Connected social accounts
- `delegate_page` - Delegate page information

All data is returned as structured JSON with null-safe fields for reliable downstream processing.

## Sample Output

```
{
  "name": "TechCorp Solutions",
  "type": "page",
  "page_id": "100012345678901",
  "url": "https://www.facebook.com/techcorpsolutions",
  "image": "https://scontent.example.com/profile.jpg",
  "followers": 45000,
  "categories": [
    "Software Company",
    "Technology Company"
  ],
  "phone": "+1-555-0123",
  "email": "contact@techcorp.com",
  "address": "123 Innovation Drive, San Francisco, CA 94105",
  "website": "https://www.techcorp.com",
  "verified": true,
  "rating": 4.7,
  "cover_image": "https://scontent.example.com/cover.jpg"
}
```

All data is delivered in structured JSON format suitable for lead generation, sales intelligence, CRM enrichment, and competitive analysis workflows.

## **Key Features:**

- 📈 Extract complete Facebook page business intelligence
- 📊 Capture follower counts, ratings, and verification status
- ⚡ Structured JSON output ready for analytics and automation
- 📈 Retrieve contact details including phone, email, and website
- 📊 Export-ready formats including JSON, CSV, and Excel
- ⚡ Scalable architecture for bulk page extraction
- 🔒 Fully cookieless architecture with no login required

## **FAQs**

**Does this scraper require Facebook login?** No. It is fully cookieless and does not require login credentials.

**Can it scrape private pages?** No. Only publicly accessible Facebook pages can be extracted.

**Can I extract multiple pages at once?** Yes. Run multiple executions or integrate via API for bulk processing.

**Other Facebook scrapers that you may find useful:**

[Facebook Page Search Scraper](https://apify.com/patient_discovery/facebook-search-pages)

[Facebook Group Posts Scraper](https://apify.com/patient_discovery/facebook-group-posts)

[Facebook Search Events Scraper](https://apify.com/patient_discovery/facebook-search-events)

[Facebook Page Details Scraper](https://apify.com/patient_discovery/facebook-page-details)

[Facebook Marketplace Details Scraper](https://apify.com/patient_discovery/facebook-marketplace-details)

[Facebook Page Reviews Scraper](https://apify.com/patient_discovery/facebook-page-reviews)

[Facebook Page Posts Scraper](https://apify.com/patient_discovery/facebook-page-posts)

[Facebook Search People Scraper](https://apify.com/patient_discovery/facebook-search-people)