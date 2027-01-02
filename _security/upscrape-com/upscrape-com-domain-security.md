---
api_specs:
- filename: upscrape-com-pinterest-api-openapi.yml
  format: yaml
  label: upscrape-com Pinterest API
  slug: upscrape-com-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upscrape-com/openapi/upscrape-com-pinterest-api-openapi.yml
- filename: upscrape-com-system-api-openapi.yml
  format: yaml
  label: upscrape-com System API
  slug: upscrape-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upscrape-com/openapi/upscrape-com-system-api-openapi.yml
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
  domain: upscrape.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 20:38:04 2027 GMT
  host: upscrape.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 20:38:04 2027 GMT
  host: docs.upscrape.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 20:38:04 2027 GMT
  host: api.upscrape.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: upscrape-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for upscrape-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: upscrape-com
provider_slug: upscrape-com
slug: upscrape-com-domain-security
source_filename: upscrape-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:38:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.upscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:38:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.upscrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:38:04 2027 GMT\n  hsts: null\ndomains:\n- domain: upscrape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upscrape-com/security/upscrape-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web Scraping
- Data Extraction
- AI Integration
- MCP
---
