---
api_specs:
- filename: scrape-ly-openapi-generated.yml
  format: yaml
  label: Scrape.ly API
  slug: scrape-ly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrape-ly/openapi/_ae-authored/scrape-ly-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: scrape.ly
  spf: true
hosts:
- cert_expires: Feb 25 10:29:27 2027 GMT
  host: scrape.ly
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrape.ly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrape.ly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scrape.ly
provider_slug: scrape-ly
slug: scrape-ly-domain-security
source_filename: scrape-ly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrape.ly\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 10:29:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scrape.ly\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrape-ly/security/scrape-ly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Scraping
- Data Extraction
- Developer Platform
- API Integration
- Marketplace
- Automation
---
