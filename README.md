🎣 WelchSec Phishing URL Analyzer

A free, browser-based phishing URL analysis tool for security researchers, incident responders, and anyone who receives a suspicious link. Analyzes URLs for 20+ phishing indicators across two phases — instant client-side checks and deeper server-side analysis via a Cloudflare Worker proxy.
Live Tool → welchsec.github.io/Phishing-Analyzer

⚠️ Legal Disclaimer

This tool is for defensive security research only.
Use it to analyze suspicious URLs you have received or are investigating as part of an authorized security role.
Do not use this tool to interact with, test, or probe live phishing infrastructure without authorization.


🧰 What It Does

Paste any suspicious URL and the tool performs a two-phase analysis:
Phase 1 — Instant Client-Side Checks
Runs immediately in the browser with no network requests:
CheckWhat It DetectsProtocolHTTP instead of HTTPS on a login/sensitive pageURL Shortenerbit.ly, tinyurl, t.co and 10+ other shortener servicesSuspicious TLD.xyz, .top, .tk, .gq, .ml, .ga, .cf, .pw and others commonly used in phishingBrand ImpersonationDomain contains a known brand name (PayPal, Amazon, Google, Microsoft, Apple, Netflix etc.) but is not the official domainTyposquattingCharacter substitutions (0→o, 1→l, rn→m) designed to look like legitimate domainsExcessive SubdomainsDeep subdomain nesting used to make URLs appear legitimatePhishing KeywordsWords like secure, verify, update, alert, suspended, confirm in the URLRaw IP AddressIP address used instead of a domain nameURL EncodingHeavy percent-encoding used to bypass filtersCredential PathLogin, signin, verify, password, account paths suggesting credential harvestingHomoglyph CharactersUnicode lookalike characters designed to impersonate legitimate domainsData URIEmbedded HTML/JS content used to deliver malicious payloads
Phase 2 — Server-Side Deep Analysis
Runs via your Cloudflare Worker for deeper checks:
CheckWhat It DetectsSecurity HeadersMissing CSP, HSTS, X-Frame-Options on the target pageDNS RecordsNo MX records (disposable/throwaway domain indicator)Fast-Flux DNSExtremely low TTL values common in phishing infrastructureDomain AgeRegistration date via RDAP — new domains are a strong phishing indicatorHTTP StatusServer response, errors suggesting hastily deployed phishing kitsIP GeolocationCountry, city, ASN, and ISP of the hosting server

📊 Risk Score

Every analyzed URL receives:

Risk Score 0–100 — calculated from the number and severity of indicators found
Risk Level — LOW / MEDIUM / HIGH / CRITICAL with color coding
Recommendation — clear plain-English advice on whether to visit the URL
Expandable sections — quick view by default, with full DNS, WHOIS, and header details available on demand

ScoreLevelMeaning0–24LOWFew or no phishing indicators25–49MEDIUMSome suspicious indicators — verify before visiting50–74HIGHMultiple high-risk indicators — avoid unless verified75–100CRITICALStrong phishing indicators — do not visit

🚀 Setup Guide

Step 1 — Deploy the Cloudflare Worker
The tool requires a Cloudflare Worker to perform server-side checks (DNS, WHOIS, headers, geolocation). This is necessary because browsers cannot make cross-origin requests directly from a static GitHub Pages site.

Go to workers.cloudflare.com and sign up — no credit card needed
Click Workers & Pages → Create Application → Create Worker
Name it something like welchsec-proxy and click Deploy
Click Edit Code, select all the default code and delete it
Copy the contents of cloudflare-worker.js from the WelchSec Recon Tool repo and paste it in
Click Deploy
Copy your Worker URL:

   https://welchsec-proxy.yourname.workers.dev

Already have a Worker from another WelchSec tool?
The same worker handles everything — just paste your existing Worker URL. No changes needed.


Step 2 — Use the Tool

Open welchsec.github.io/Phishing-Analyzer
Paste your Cloudflare Worker URL into the Worker URL field
Paste the suspicious URL into the analysis bar
Click ▶ ANALYZE
Review the risk score, findings, and recommendation


💡 Usage Tips

When to Use This Tool

You received a suspicious email with a link and want to check it before clicking
A colleague forwarded a link that looks like it might be spoofing a known brand
You are investigating a reported phishing attempt as part of incident response
You want to verify whether a URL shared on social media is legitimate

Reading the Results

CRITICAL findings (brand impersonation, homoglyphs, very new domain) are strong indicators — treat the URL as malicious unless proven otherwise
Domain age is one of the most reliable indicators — phishing domains are typically registered days or weeks before a campaign
A LOW risk score does not guarantee safety — sophisticated phishing sites can pass automated checks. Always verify through official channels.
Missing security headers on their own are not phishing indicators — they are common on legitimate sites too. Look at the full picture.

Handling Suspicious URLs Safely

Never paste the URL directly into a browser before analyzing it
If you must visit a suspicious URL, use an isolated virtual machine or a sandboxing service like any.run or urlscan.io
Report confirmed phishing URLs to Google Safe Browsing and PhishTank


💰 Cost

ComponentCostGitHub Pages hostingFreeCloudflare WorkerFree (100k requests/day)RDAP / WHOIS lookupFreeipapi.co geolocationFree tierDNS-over-HTTPSFree

🔧 Troubleshooting

Phase 2 checks show no data
Your Cloudflare Worker URL is missing or incorrect. Make sure you have deployed the worker and pasted the full URL including https://.
Domain age shows "—"
RDAP data is not available for all domains, particularly country-code TLDs (.uk, .de, .au etc.). This is a limitation of the public RDAP service.
Risk score seems low for an obviously suspicious URL
The tool scores based on detectable technical indicators. A well-crafted phishing site may score lower than expected. Always use judgment alongside the automated score.
GitHub Pages shows the README instead of the tool
The HTML file must be named exactly index.html. Rename it in GitHub if needed.

🔗 Related Tools

ToolDescriptionLinkRecon Suite9-module recon toolkit for bug bountywelchsec.github.io/Recon-ToolIntrusion ReportDFIR-style reports from live threat intelwelchsec.github.io/Intrusion-ReportTTP ReportAI-powered MITRE ATT&CK threat intelligencewelchsec.github.io/TTP-Threat-ReportOSINT DashboardDomain intelligence aggregatorwelchsec.github.io/OSINT-Dashboard
All tools share the same Cloudflare Worker — one deployment handles everything.

📬 Contact
Built by @welchsec
