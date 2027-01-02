---
api_specs:
- filename: irmu-com-booking-api-openapi.yml
  format: yaml
  label: Irmu Booking API
  slug: irmu-com-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/irmu-com/openapi/irmu-com-booking-api-openapi.yml
- filename: irmu-com-crawl-api-openapi.yml
  format: yaml
  label: Irmu Crawl API
  slug: irmu-com-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/irmu-com/openapi/irmu-com-crawl-api-openapi.yml
- filename: irmu-com-google-api-openapi.yml
  format: yaml
  label: Irmu Google API
  slug: irmu-com-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/irmu-com/openapi/irmu-com-google-api-openapi.yml
- filename: irmu-com-screenshot-api-openapi.yml
  format: yaml
  label: Irmu Screenshot API
  slug: irmu-com-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/irmu-com/openapi/irmu-com-screenshot-api-openapi.yml
- filename: irmu-com-chat-gpt-api-openapi.yml
  format: yaml
  label: Irmu Chat GPT API
  slug: irmu-com-chat-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/irmu-com/openapi/irmu-com-chat-gpt-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: irmu.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 18:31:12 2027 GMT
  host: irmu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 11:31:02 2027 GMT
  host: app.irmu.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Irmu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Irmu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Irmu
provider_slug: irmu-com
slug: irmu-com-domain-security
source_filename: irmu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: irmu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:31:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.irmu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:31:02 2027 GMT\n  hsts: false\ndomains:\n- domain: irmu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/irmu-com/security/irmu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Scraping
- Developer Tools
- Automation
- Data Extraction
- Company
---
