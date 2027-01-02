---
api_specs:
- filename: scrapfly-scraping-api-openapi.yml
  format: yaml
  label: Scrapfly Scraping API
  slug: scrapfly-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapfly/openapi/scrapfly-scraping-api-openapi.yml
- filename: scrapfly-screenshots-api-openapi.yml
  format: yaml
  label: Scrapfly Screenshots API
  slug: scrapfly-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapfly/openapi/scrapfly-screenshots-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "entrust.net"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: scrapfly.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - stripe
  - twilio
hosts:
- cert_expires: Jan 25 12:30:46 2027 GMT
  host: www.scrapfly.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 12:30:46 2027 GMT
  host: scrapfly.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 12:30:46 2027 GMT
  host: api.scrapfly.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Scrapfly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scrapfly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Scrapfly
provider_slug: scrapfly
slug: scrapfly-domain-security
source_filename: scrapfly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scrapfly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:30:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: scrapfly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:30:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.scrapfly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:30:46 2027 GMT\n  hsts: null\ndomains:\n- domain: scrapfly.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue\
  \ \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapfly/security/scrapfly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Data Extraction
- Screenshots
- Web Scraping
- Proxies
- Browser Automation
- A2A
---
