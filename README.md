# Apple India Gifting & Sales Transactions (2024–2026)

**678,647 transaction lines · 48 columns · 27 Oct 2024 – 26 Oct 2026 · INR**

A large, analysis-ready retail dataset that combines **real Apple India product, price and store information** with **synthetic (simulated) customers and transactions**. It covers iPhone, Mac, iPad, Apple Watch, AirPods, accessories, Home & TV and Apple Gift Cards. Purchases run through Apple's own stores and website, authorised resellers, Amazon and Flipkart, with a focus on **gifting occasions on the Indian calendar** such as Diwali, Raksha Bandhan, weddings, Valentine's Day and corporate gifting.

> ⚠️ **This is not Apple's sales data.** Every customer, order, quantity, discount, rating and revenue figure is simulated. The product catalogue, prices, launch dates and store details are based on public information. This dataset is not affiliated with, endorsed by or sponsored by Apple Inc.

---

## 📌 What is real and what is synthetic

| Element | Real or synthetic | Notes |
|---|---|---|
| Product names, models, configurations (storage, chip, size), colours | **Real** | 57 product families, from iPhone 15 to iPhone 18 Pro Max |
| India launch / release dates | **Real** | Products only appear in the data after their India release date |
| Discontinuation dates | **Real (approximate)** | e.g. iPhone 16 Pro stops selling on 9 Sep 2025, iPhone 17 Pro on 9 Sep 2026 |
| India MRPs (GST-inclusive) and price changes | **Real for key models, approximate for others** | iPhone, Mac, Watch and AirPods prices checked against Indian news reports, including the Sept 2025 iPhone 16 cut and the Sept 2026 price hikes. Some accessory and older-model prices are best-known MRPs |
| Apple retail stores in India and their opening dates | **Real** | BKC, Saket, Hebbal, Koregaon Park, Noida, Borivali. Each store only records sales after its real opening date |
| Reseller chains, marketplaces, Indian banks, cities and states | **Real names** | Used as labels only. No real figures attached |
| Indian festival and gifting calendar | **Real dates** | Diwali, Navratri, Raksha Bandhan, Holi, Akshaya Tritiya, Valentine's, Mother's/Father's Day, wedding season |
| Customers, demographics, Customer IDs | **Synthetic** | Fictional IDs only. No real people, names, phones or emails |
| Orders, quantities, discounts, trade-ins, payments, ratings, returns | **Synthetic** | Generated with realistic rules (see *Built-in patterns*) |
| Revenue totals and channel / city mix | **Synthetic** | Plausible, but not Apple India's actual numbers |
| StockCode (SKU) | **Synthetic** | Not real Apple part numbers |
| AppleCare+ prices | **Estimated** | About 11–15% of device MRP |

The table layout (invoice lines, "C"-prefixed reversal invoices, guest checkouts and repeat customers) is modelled on the public **UCI Online Retail II** dataset. **No rows from that dataset are included.**

---

## 📁 Files

### 1. `Apple-India_gifting_FULLDATA.csv` — full dataset (~250 MB)
- **678,647 rows × 48 columns**, one row per invoice line
- 656,396 sales · 16,615 returns · 5,636 cancellations
- 439,484 invoices · 123,443 identified customers (incl. 1,239 corporate accounts) plus guest checkouts
- 57 product families · 365 SKUs · 8 categories · 42 colours
- 40 cities across 22 states / UTs
- **Date format:** `InvoiceDate` is `DD-MM-YYYY HH:MM` (IST) and `Product_Launch_Date` is `DD-MM-YYYY`
  - pandas: `pd.to_datetime(df.InvoiceDate, format="%d-%m-%Y %H:%M")`

### 2. `Apple_India_Gifting-SAMPLEData.xlsx` — guide and sample workbook
| Sheet | Contents |
|---|---|
| `Read_Me` | Overview, what's real vs synthetic, built-in patterns |
| `Data_Dictionary` | All 48 columns: type, description, example value, % blank |
| `Product_Catalog` | Every product variant: category, family, configuration, available-from / until dates, **MRP history in INR**, colours |
| `Sample_5000` | 5,000 random rows of the full dataset, for a quick look in Excel |

---

## 🧾 Column dictionary

**Transaction**
| Column | Description |
|---|---|
| `Invoice` | 7-digit invoice number, chronological. Return / cancellation invoices are prefixed with `C` |
| `Transaction_Type` | `Sale`, `Return` (within 14 days) or `Cancellation` (online order cancelled before dispatch) |
| `Original_Invoice` | For returns / cancellations: the sale invoice being reversed |
| `InvoiceDate` | Date and time of the transaction (IST) |
| `Order_Status` | `Completed`, `Returned` or `Cancelled` |
| `Return_Reason` | e.g. Gift not liked, Duplicate gift, Wrong colour / configuration, Defective / DOA, Better price elsewhere, Ordered by mistake, Delivery date too late |

**Product**
| Column | Description |
|---|---|
| `StockCode` | Synthetic SKU: `FAMILY-CONFIG-COLOUR` |
| `Description` | Product name, configuration and colour |
| `Category` | iPhone, Mac, iPad, Apple Watch, AirPods, Accessories, Home & TV, Gift Card |
| `Product_Family` | e.g. *iPhone 17 Pro*, *MacBook Air 13-inch (M4)*, *AirPods Pro 3* |
| `Configuration` | Storage / chip / RAM / size / connectivity variant |
| `Color` | Official colour name (gift cards: Digital / Physical) |
| `Product_Launch_Date` | India release date |

**Pricing and amounts (INR)**
| Column | Description |
|---|---|
| `Quantity` | Units. Negative on return / cancellation rows. Corporate bulk orders range from 5 to 600 units |
| `Unit_Price_INR` | MRP on the transaction date (GST-inclusive) |
| `Gross_Amount_INR` | Unit price × quantity |
| `Discount_Type` | No Discount, Marketplace Deal, Festive Sale, Reseller Discount, Education Pricing, Volume Discount, Bank Offer (can stack, e.g. `Reseller Discount + Bank Offer`) |
| `Discount_Amount_INR` | Total discount on the line, including bank instant cashback |
| `Trade_In_Device` / `Trade_In_Credit_INR` | Old iPhone traded in and the credit given |
| `Net_Amount_INR` | Gross − discount − trade-in credit |
| `GST_Amount_INR` | 18% GST portion of net (net × 18/118). 0 for gift cards |
| `AppleCare_Plus` / `AppleCare_Price_INR` | Whether AppleCare+ was bought, and its price × quantity |
| `Total_Amount_INR` | Net + AppleCare+. **Main revenue measure** |

**Customer**
| Column | Description |
|---|---|
| `Customer_ID` | `CUST-xxxxxx` (retail) or `CORP-xxxx` (corporate). Blank = guest checkout |
| `Customer_Type` | New (first purchase in the dataset), Returning, Guest |
| `Customer_Segment` | Individual, Student, Corporate, Guest |
| `Company_Industry` | Corporate accounts only (IT Services, BFSI, Consulting, Pharma, Startup / Tech, …) |
| `Gender`, `Age_Group` | Retail customers only (blank for guests and corporate) |
| `City`, `State`, `City_Tier`, `Region` | Customer / delivery location (Tier 1–3; North, South, East, West, Central, Northeast) |

**Channel and payment**
| Column | Description |
|---|---|
| `Channel` | Apple Store Online, Apple Retail Store, Authorised Reseller, Amazon, Flipkart, Apple Business (Direct) |
| `Store_or_Partner` | apple.com/in, Apple BKC / Saket / Hebbal / Koregaon Park / Noida / Borivali, Croma, Reliance Digital, Imagine (Ample), Unicorn Store, Vijay Sales, iPlanet, Amazon.in, Flipkart, Apple Business Team |
| `Payment_Method` | UPI, Credit Card, Debit Card, No-Cost EMI, Net Banking, Cash, Cash on Delivery, Corporate Bank Transfer, Corporate Credit Card |
| `Card_Bank` | HDFC, ICICI, SBI, Axis, Kotak, American Express, Other |
| `EMI_Tenure_Months` | 3, 6, 9, 12, 18 or 24 (No-Cost EMI only) |

**Gifting and fulfilment**
| Column | Description |
|---|---|
| `Is_Gift` | Yes / No. About 41% of sale lines are gifts. All corporate orders are gifts |
| `Occasion` | 25 values: Diwali, Birthday, Anniversary, Wedding, Raksha Bandhan, Valentine's Day, Christmas & New Year, Navratri / Dussehra, Holi, Akshaya Tritiya, Mother's / Father's Day, Graduation / Back to College, Diwali Corporate Gifting, Employee Onboarding, Client Appreciation, … or `Self Purchase` |
| `Recipient` | Partner, Friend, Family, Child, Sibling, Parent, Mother, Father, Colleague, Relative, Employees, Clients, Self, … |
| `Gift_Message`, `Engraving` | Yes / No. Engraving is only offered online, on engravable products |
| `Fulfilment_Type` | In-Store Purchase, Store Pickup, Express Delivery, Standard Delivery, Bulk Delivery |
| `Delivery_Days` | Days to delivery or pickup (0 = same day) |
| `Customer_Rating` | 1–5. About 70% blank, because not every customer leaves a rating |

---

## 🔍 Built-in patterns to discover

- **Seasonality:** sales spike around Diwali, iPhone launch weeks (Sept 2025 and Sept 2026), Amazon / Flipkart festive sales, Christmas, Valentine's and Raksha Bandhan. Corporate gifting peaks before Diwali, in December and in March (financial year-end).
- **Product lifecycle:** new models get a surge at launch and replace their predecessors. Discontinued models stop selling on their real dates.
- **Real price changes:** the iPhone 16 price cut in Sept 2025, and the hikes on iPhone 17 / Air / 17e / 16 in Sept 2026.
- **Channel economics:** marketplaces give deeper discounts, especially on older models and during sale events. Bank cashback offers apply only on Apple's own channels and authorised resellers, with eligible cards. Students get education pricing on Mac and iPad.
- **Store roll-out:** new Apple stores (Hebbal, Koregaon Park, Noida, Borivali) start taking sales only from their opening dates.
- **Customer behaviour:** repeat vs one-time buyers, guest checkouts, EMI for high-value orders, UPI for low-value orders, and gift returns ("Duplicate gift", "Gift not liked").
- **Long-term growth:** a gradual upward trend over the two years.

---

## 💡 What you can do with it

**Analysis and BI**
- Exploratory data analysis, and sales / revenue dashboards in Power BI, Tableau, Looker Studio or Excel
- Category, channel, city-tier and regional performance
- Festival and occasion analysis: what India gifts, to whom, and when
- Discount, bank-offer and trade-in effectiveness
- Store-opening impact analysis (before / after a new Apple store)

**Customer analytics**
- RFM segmentation, cohort analysis and retention curves
- Customer lifetime value (CLV) estimation
- New vs returning customer behaviour, and B2B vs B2C comparison

**Machine learning**
- Time-series sales forecasting at daily, weekly or monthly level, including holiday effects
- Return / cancellation prediction (classification)
- Gift vs self-purchase prediction
- AppleCare+ attach-rate prediction
- Customer rating prediction
- Market basket analysis and association rules (multi-line invoices), and product recommendations
- Price elasticity and promotion-uplift modelling

**Learning and practice**
- SQL practice: joins via `Original_Invoice`, window functions, cohort queries
- pandas / Polars performance practice on ~680k rows
- Teaching datasets for retail analytics, statistics and data-visualisation courses
- Portfolio and case-study projects

---

## ⚠️ Limitations

- **Synthetic transactions.** Don't use it to draw conclusions about Apple's real business or market share in India.
- Some prices are approximate (older accessories, some Mac and iPad configurations). AppleCare+ prices are estimates. iPhone 18 Pro / Pro Max prices are from launch reports in September 2026.
- MacBook Pro M4 Pro models are kept on sale until the end of the period. Apple may have replaced them earlier.
- AirPods and Apple Watch carry a higher revenue share than they would in reality, because of corporate bulk gifting.
- The data is clean: there are no typos, duplicate rows or corrupt values. Blank cells are intentional (guest checkouts, unrated orders, fields that don't apply).
- October 2024 is a partial month, starting on 27 Oct. The data ends on 26 Oct 2026, so Diwali 2026 (8 Nov) appears only as the pre-festival run-up.

---

## 📚 Sources (for the real elements)

**iPhone prices and launches**
- Croma — iPhone 17 series prices in India: https://www.croma.com/unboxed/iphone-17-iphone-17-pro-prices-in-india
- t2 Online — India pricing of iPhone 17 series, iPhone Air, AirPods Pro 3, Apple Watch Series 11 / SE 3 / Ultra 3: https://t2online.in/tech/tech-news/india-pricing-and-availability-of-iphone-17-series--iphone-air--airpods-3-and-new-apple-watch-variants/2001031
- ETV Bharat — iPhone 17e launch in India: https://www.etvbharat.com/en/technology/apple-launches-iphone-17e-in-india-price-specifications-availability-enn26030301176
- ETV Bharat — iPhone 18 Pro / Pro Max launch and India prices: https://www.etvbharat.com/amp/en/technology/apple-launches-iphone-18-pro-and-iphone-18-pro-max-take-huge-leaps-in-battery-life-advanced-camera-system-enn26090908222
- ETV Bharat — iPhone price hikes in India after the iPhone 18 Pro launch (Sept 2026): https://www.etvbharat.com/en/technology/iphone-17-iphone-17-price-hike-india-iphone-air-new-price-iphone-17e-price-hike-enn26091004687
- IBTimes India — 2025 vs 2026 iPhone prices in India: https://www.ibtimes.co.in/apple-hikes-iphone-prices-india-check-2025-vs-2026-prices-iphone-17-17e-air-16-905695

**Mac and iPad**
- ETV Bharat — MacBook Air (M5, 2026) India launch and prices: https://www.etvbharat.com/amp/en/technology/apple-macbook-air-2026-launched-in-india-price-specifications-enn26030401257
- Digit — MacBook Pro with M5 India prices: https://www.digit.in/news/laptops/macbook-pro-with-m5-chip-goes-on-sale-how-to-order-india-price-and-other-details.html
- Deccan Chronicle — iPad lineup prices in India: https://deccanchronicle.com/technology/ipad-air-ipad-pro-specifications-prices-893489

**Apple retail stores in India**
- Apple Newsroom — Apple Borivali opening (lists the India stores): https://www.apple.com/in/newsroom/2026/02/apple-borivali-opens-in-mumbai-this-thursday-february-26/
- Apple Newsroom — Apple Noida opening, 11 Dec 2025: https://www.apple.com/in/newsroom/2025/12/apple-noida-opens-to-customers-this-thursday-december-11/
- Apple Newsroom — Apple Koregaon Park (Pune) opening, 4 Sep 2025: https://www.apple.com/newsroom/2025/09/apple-koregaon-park-opens-to-customers-this-thursday-september-4-in-pune
- ETV Bharat — Apple Hebbal (Bengaluru) opening, 2 Sep 2025: https://www.etvbharat.com/en/!technology/apple-to-open-third-india-retail-store-in-bengaluru-on-september-2-enn25082203681

**Structure inspiration**
- Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/502/online+retail+ii (structure only; no data copied)

Other product prices, release dates and festival dates come from widely published public information.

---

## 📜 License

**CC0 1.0 Universal (Public Domain Dedication).** Free for any use, personal, academic or commercial, with no permission needed. Credit is appreciated but not required.

*Apple, iPhone, iPad, Mac, MacBook, Apple Watch, AirPods, AirTag, HomePod, Apple TV and AppleCare are trademarks of Apple Inc. Other company and bank names are trademarks of their respective owners. They are used here for identification only. This dataset is an independent educational project and is not affiliated with or endorsed by any of these companies.*
