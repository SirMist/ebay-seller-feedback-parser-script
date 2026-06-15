[Ebay Seller Feedback Parser Script](https://apify.com/hello.datawizards/ebay-seller-feedback-parser-script?fpr=data)

---

# 📦 Ebay Seller Feedback Parser Script · Apify Actor

Extract **detailed seller feedback** from eBay listings in structured JSON format – ideal for market analysis, competitor tracking, and e-commerce research.
Built and maintained by [DataWizards](https://linkedin.com/in/data-wizards-aa8080342).

---

## 📌 What Is `Ebay Seller Feedback Parser Script`?

The `Ebay Seller Feedback Parser Script` Apify Actor allows you to **scrape seller feedback and item reviews from eBay listings**. It provides details like seller name, total stars, price, publication date, item title, and full feedback description – no login or manual browsing required.

It’s perfect for resellers, data analysts, researchers, and developers who need accurate feedback insights for market intelligence and quality assessment.

---

## 🧠 Key Features

- ✅ **Structured JSON output** of seller feedback
- ✅ Captures seller name, total star rating, price, published date, item title, and detailed feedback description
- ✅ Supports **multiple eBay item URLs**
- ✅ Proxy support via Apify Proxy (including **RESIDENTIAL IPs**)
- ✅ Fast, reliable, and easy to integrate

---

## 🛠️ Input Schema

Here’s how to use the actor:

```
{
  "urls": [
    "https://www.ebay.com/itm/1234567890"
  ],
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

### 🔐 Proxy Configuration

- **useApifyProxy**: Set to `true` (required)
- **apifyProxyGroups**: Use `"RESIDENTIAL"` for higher success rate and reduced blocking

---

## 📤 Output Example

```
[
  {
    "name": "e***e",
    "total star": "338",
    "price": "US $31.00",
    "published date": "Past 6 months",
    "disceription": "Brand new/sealed as described. Some small damage to the back right corner of the box, but still affects the appearance. In great shape otherwise! Was a great price, cheaper than Amazon & Best Buy listings...",
    "item title": "Doom Anthology Xbox - For Xbox Series X and Xbox One - Rated M+17 (Mature) - Fir (#"
  }
]
```

---

## 🚀 Use Cases

- 🛍️ **Reseller Market Analysis** – Evaluate sellers’ reliability and item quality
- 📈 **Competitor Monitoring** – Track seller performance and trends
- 🤖 **E-commerce Research** – Collect data for price comparison or market research
- 📊 **Analytics Dashboards** – Integrate feedback data into performance dashboards

---

## ✅ Best Practices

- Use residential proxies for large-scale scraping
- Verify input URLs for correctness
- Avoid excessive repeated requests to prevent throttling

---

## 🤝 Support

Need custom fields, simplified outputs, or integration help?
**DataWizards are here for you!**
📩 Email: [hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)
✉️ **Subject**: `Ebay Seller Feedback Parser Script – Support Request`
🔗 Connect: [linkedin.com/in/data-wizards-aa8080342](https://linkedin.com/in/data-wizards-aa8080342)

---

## 🧰 Need Something More?

Whether you want **customized scraping, API integration, or simpler JSON output**, we’ve got your back.
💡 *DataWizards = smart, fast, and scalable data extraction.*

---

## 💬 Feedback & Bugs

Spotted a bug or want a new feature?
📧 Email: `hello.datawizard@gmail.com`
🛠️ **Subject**: `Bug Report – Ebay Seller Feedback Parser Script`
Or open an issue directly on [Apify](https://apify.com/).

---

### 🏁 Start scraping smarter with `Ebay Seller Feedback Parser Script` — the easiest way to extract eBay seller feedback like a pro.