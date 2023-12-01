# Database Schema Description

## Table: Users
- **UserID (INT, PRIMARY KEY):** Unique identifier for each user.
- **Username (VARCHAR(255)):** User's username.
- **Password (VARCHAR(255)):** User's password.
- **IsGoogleAccount (BOOLEAN)** User connected with google account or not
- **GoogleToken (VARCHAR(255))** If "IsGoogleAccount" is False, then GoogleToken Is Automatically set to null
- **VirusTotalAPIKey (VARCHAR(255))** User's unique API for Virus Total
- **Email (VARCHAR(255))** User's Email Account

## Table: Websites
- **WebsiteID (INT, PRIMARY KEY):** Unique identifier for each website.
- **URL (VARCHAR(255)):** URL of the website.
- **LastScannedDate (DATE):** Date of the last scan for the website.
- **IsSecure (BOOLEAN):** Indicates whether the website is secure.

## Table: Scans
- **ScanID (INT, PRIMARY KEY):** Unique identifier for each scan.
- **WebsiteID (INT, FOREIGN KEY):** References the `Websites` table, linking the scan to a specific website.
- **ScanDate (DATE):** Date of the scan.
- **PhishingScore (INT):** Score indicating the likelihood of phishing.

## Table: EmailScans
- **EmailScanID (INT, PRIMARY KEY):** Unique identifier for each email scan.
- **UserID (INT, FOREIGN KEY):** References the `Users` table, linking the email scan to a specific user.
- **LastScanDate (DATE):** Date of the last email scan.
- **IsSecure (BOOLEAN):** Indicates whether the email account is secure.
- **IsSuspicious(BOOLEAN)** If user's account is under investiogation for suspicious activity.
- **SenderAddress(VARCHAR(255))** Sender's Email address
- **IsSenderBlacklisted(BOOLEAN)** If sender sent a phishing Email

## Table: WebsiteStatistics
- **StatisticID (INT, PRIMARY KEY):** Unique identifier for each website statistic.
- **WebsiteID (INT, FOREIGN KEY):** References the `Websites` table, linking the statistic to a specific website.
- **VisitDate (DATE):** Date of the website visit.
- **IsSafe (BOOLEAN):** Indicates whether the website is safe.
- **IsMalicious (BOOLEAN):** Indicates whether the website is malicious.
- **IsBlacklisted (BOOLEAN):** Indicates whether the website is blacklisted.
- **IsWhitelisted (BOOLEAN):** Indicates whether the website is whitelisted.


![image](https://github.com/MoroccanTea/PhishMeNot/assets/100418211/c96eac07-ac73-4394-a1a9-6db6f5430fd0)


## Link To Database

(https://we.tl/t-NBrI0Y2A2Z)