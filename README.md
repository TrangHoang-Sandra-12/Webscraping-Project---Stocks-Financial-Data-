# Webscraping Project - Stocks Financial Data 

**Developed By**:
1. Tram Anh Hoang - SN: 477224
2. Trang Hoang - SN: 476929

## 1. Project Overview
### 1.1. Background context for this idea

The Vietnamese stock market is a potential but still young market with rapid growth and a clear dominance of retail investors, who account for 89-90% of trading volume. However, investors, especially new entrants, face many major challenges. Financial data is scattered across multiple platforms such as CafeF and CoPhieu68 , making it difficult to access aggregated and structured information. There is no centralized, reliable data source to help investors make fact-based decisions, leading to an over-reliance on speculation and rumor trading, which increases market volatility.

 Manual data collection and analysis is not only time-consuming, but also error-prone and difficult to scale, especially for portfolios with thousands of stocks. To solve this problem, we rely on automation and intelligent data pipelines that extract, cleanse and consolidate data from various sources. This not only helps asset managers make faster and more accurate decisions, but also provides retail investors with a trusted data platform that helps them access transparent information and make better investment decisions.

### 1.2. Objective & Expected Outcomes

Our goal is to build an intelligent financial data system that makes it easier for investors and asset managers to access transparent, accurate and structured information. To achieve this, we focus on automating data collection, standardizing and consolidating information from different sources and providing structured data sets for analysis and investment decisions.

First, we have developed an automated web crawler to extract equity financial data from multiple trusted sources in Vietnam. This eliminates the need for manual collection methods, reduces errors and speeds up data processing. Next, we will focus on cleaning and standardizing the financial data of more than 1,500 listed stocks to ensure the consistency and continuity of key figures over many years.

The project will focus on key information such as company profiles, historical price data, financial reports and key financial indicators. This helps investors to gain a more comprehensive and accurate overview of the market, limit speculation based on rumors and improve the quality of investment decisions. With a transparent and structured data system, we aim to support asset managers in analyzing and constructing investment portfolios in a more scientific and effective way.

### 1.3. Legal Consideration

To ensure that our data collection process is both legal and ethical, we adhere to three important principles. Firstly, we only collect public data from CafeF and CoPhieu68, do not require registration, do not bypass paywalls and do not violate the platforms' terms of use. An analysis of the robots.txt of both websites shows that there are no restrictions on the collection of public data, including stock prices, financial reports and technical indicators. Furthermore, the platforms' terms of use do not explicitly prohibit automated data collection for non-commercial, research and educational purposes. Second, we use responsible data collection methods to ensure that the websites' servers are not burdened. The data collection system simulates real user behavior, including latency between requests and load limiting by ThreadPool, which contributes to the stability of the underlying platform. At the same time, we strictly adhere to privacy regulations and do not collect any personal data from users, such as accounts or emails.

Finally, our goal is purely academic. The data collected is used for research, analysis and learning purposes, not for redistribution or commercialization. Both CafeF and CoPhieu68 demonstrably allow public data collection, which underlines that our method is in line with applicable regulations and respects the interests of these platforms.
