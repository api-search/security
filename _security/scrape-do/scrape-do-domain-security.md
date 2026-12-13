---
api_specs:
- filename: scrape-do-openapi-generated.yml
  format: yaml
  label: Scrape.do API
  slug: scrape-do-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrape-do/openapi/_ae-authored/scrape-do-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: scrape.do
  spf: true
hosts:
- cert_expires: Feb 26 13:55:16 2027 GMT
  host: scrape.do
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scrape.do Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrape.do, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Scrape.do
provider_slug: scrape-do
slug: scrape-do-domain-security
source_filename: scrape-do-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrape.do\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:55:16 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: scrape.do\n  dnssec: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrape-do/security/scrape-do-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Web Scraping
- Data Extraction
- Proxies
---
