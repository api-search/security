---
api_specs:
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI Google Maps API
  slug: hybridapi-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SEO API
  slug: hybridapi-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SERP API
  slug: hybridapi-com-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI TikTok API
  slug: hybridapi-com-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: yepapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 15:54:39 2027 GMT
  host: www.yepapi.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 21 15:54:39 2027 GMT
  host: docs.yepapi.com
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
- cert_expires: Feb 21 15:54:39 2027 GMT
  host: api.yepapi.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HybridAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HybridAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: HybridAPI
provider_slug: hybridapi-com
slug: hybridapi-com-domain-security
source_filename: hybridapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: false\n- host: api.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: false\ndomains:\n- domain: yepapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hybridapi-com/security/hybridapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEO
- SERP
- Web Scraping
- AI Models
- Marketing
---
