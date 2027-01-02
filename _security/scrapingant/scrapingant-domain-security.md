---
api_specs:
- filename: scrapingant-scraping-api-openapi.yml
  format: yaml
  label: ScrapingAnt Scraping API
  slug: scrapingant-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-scraping-api-openapi.yml
- filename: scrapingant-usage-api-openapi.yml
  format: yaml
  label: ScrapingAnt Usage API
  slug: scrapingant-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-usage-api-openapi.yml
- filename: scrapingant-general-api-openapi.yml
  format: yaml
  label: ScrapingAnt General API
  slug: scrapingant-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapingant/openapi/scrapingant-general-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scrapingant.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 21:17:04 2027 GMT
  host: scrapingant.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 10:44:57 2027 GMT
  host: api.scrapingant.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 06:43:41 2027 GMT
  host: docs.scrapingant.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ScrapingAnt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScrapingAnt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ScrapingAnt
provider_slug: scrapingant
slug: scrapingant-domain-security
source_filename: scrapingant-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapingant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:17:04 2027 GMT\n  hsts: false\n- host: api.scrapingant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:44:57 2027 GMT\n  hsts: null\n- host: docs.scrapingant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 06:43:41 2027 GMT\n  hsts: false\ndomains:\n- domain: scrapingant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapingant/security/scrapingant-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Extraction
- Proxies
- Web Scraping
- Browser Automation
- AI Agents
- MCP
- LLM
- Data Collection
- Web Data
---
