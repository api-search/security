---
api_specs:
- filename: scrapingbee-google-search-api-api-openapi.yml
  format: yaml
  label: ScrapingBee Google Search API
  slug: scrapingbee-google-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingbee/openapi/scrapingbee-google-search-api-api-openapi.yml
- filename: scrapingbee-html-api-api-openapi.yml
  format: yaml
  label: ScrapingBee HTML API
  slug: scrapingbee-html-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingbee/openapi/scrapingbee-html-api-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: scrapingbee.com
  spf: true
hosts:
- cert_expires: Mar 10 06:11:13 2027 GMT
  host: www.scrapingbee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 15 06:15:57 2027 GMT
  host: app.scrapingbee.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ScrapingBee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScrapingBee, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ScrapingBee
provider_slug: scrapingbee
slug: scrapingbee-domain-security
source_filename: scrapingbee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scrapingbee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:11:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.scrapingbee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:15:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: scrapingbee.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapingbee/security/scrapingbee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Extraction
- Anti-Bot
- Data Aggregation
- Data Extraction
- Browser Automation
- JavaScript Rendering
- Proxy Rotation
- Screenshots
- Search Engines
- Web Scraping
---
