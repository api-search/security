---
api_specs:
- filename: oxylabs-login-api-openapi.yml
  format: yaml
  label: Oxylabs Login API
  slug: oxylabs-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxylabs/openapi/oxylabs-login-api-openapi.yml
- filename: oxylabs-queries-api-openapi.yml
  format: yaml
  label: Oxylabs Queries API
  slug: oxylabs-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxylabs/openapi/oxylabs-queries-api-openapi.yml
- filename: oxylabs-stats-api-openapi.yml
  format: yaml
  label: Oxylabs Stats API
  slug: oxylabs-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxylabs/openapi/oxylabs-stats-api-openapi.yml
- filename: oxylabs-users-api-openapi.yml
  format: yaml
  label: Oxylabs Users API
  slug: oxylabs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxylabs/openapi/oxylabs-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: oxylabs.io
  spf: true
hosts:
- cert_expires: Mar  3 15:28:40 2027 GMT
  host: oxylabs.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 24 17:14:39 2027 GMT
  host: developers.oxylabs.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 12:06:26 2027 GMT
  host: realtime.oxylabs.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oxylabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oxylabs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oxylabs
provider_slug: oxylabs
slug: oxylabs-domain-security
source_filename: oxylabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oxylabs.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:28:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.oxylabs.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:14:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: realtime.oxylabs.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:06:26 2027 GMT\n  hsts: null\ndomains:\n- domain: oxylabs.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oxylabs/security/oxylabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Web Scraping
- Bot Mitigation Bypass
- CAPTCHA Solving
- Data Extraction
- Datacenter Proxies
- Datasets
- E-Commerce Data
- Browser Automation
- ISP Proxies
- Mobile Proxies
- Proxies
- Residential Proxies
- SERP
- Scraper API
- Web Scraping
- Web Data
- Web Intelligence
- Web Unblocker
---
