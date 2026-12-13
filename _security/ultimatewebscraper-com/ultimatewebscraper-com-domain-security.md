---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ultimatewebscraper.com
  spf: true
hosts:
- cert_expires: Feb 10 19:25:32 2027 GMT
  host: ultimatewebscraper.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ultimate Web Scraper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ultimate Web Scraper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ultimate Web Scraper
provider_slug: ultimatewebscraper-com
slug: ultimatewebscraper-com-domain-security
source_filename: ultimatewebscraper-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ultimatewebscraper.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:25:32 2027 GMT\n  hsts: false\ndomains:\n- domain: ultimatewebscraper.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ultimatewebscraper-com/security/ultimatewebscraper-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Scraping
- Data Extraction
- Chrome Extension
- No-Code
- AI Integration
- Cloud Platform
---
