 Web Scraping: Largest US Companies by Revenue
 
📌 Project Overview

This project performs web scraping on the Wikipedia page List of largest companies in the United States by revenue
.

The goal is to extract structured data (rank, company name, industry, revenue, employees, etc.) from the table and save it into a CSV/JSON format for analysis or further processing.

⚠️ Note: This project is for educational purposes only. Wikipedia provides an API (MediaWiki API) that should be preferred for production use.

📊 Sample Output Structure
rank	name	industry	revenue_usd_millions	revenue_growth	employees	headquarters
⚠️ Important Notes

Respect the website’s robots.txt and scraping policies.

Always include a custom User-Agent with contact info.

Do not overload Wikipedia with requests; use rate limiting.

Prefer using the Wikipedia API (MediaWiki API) when possible.


📅 Citation


If you use this dataset, please cite it properly:

Source: Wikipedia — List of largest companies in the United States by revenue (accessed YYYY-MM-DD).


🔮 Future Improvements


Replace HTML parsing with the official Wikipedia API.

Clean and normalize numeric values (revenues, employees).

Automate updates with GitHub Actions or cron jobs.

Store results in a database for advanced analysis.
