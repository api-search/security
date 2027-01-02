---
api_specs:
- filename: yepapi-email-api-openapi.yml
  format: yaml
  label: YepAPI Email API
  slug: yepapi-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yepapi/openapi/yepapi-email-api-openapi.yml
- filename: yepapi-maps-api-openapi.yml
  format: yaml
  label: YepAPI Maps API
  slug: yepapi-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yepapi/openapi/yepapi-maps-api-openapi.yml
- filename: yepapi-seo-api-openapi.yml
  format: yaml
  label: YepAPI Seo API
  slug: yepapi-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yepapi/openapi/yepapi-seo-api-openapi.yml
- filename: yepapi-serp-api-openapi.yml
  format: yaml
  label: YepAPI Serp API
  slug: yepapi-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yepapi/openapi/yepapi-serp-api-openapi.yml
- filename: yepapi-tiktok-api-openapi.yml
  format: yaml
  label: YepAPI Tiktok API
  slug: yepapi-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yepapi/openapi/yepapi-tiktok-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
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
name: YepAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YepAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: YepAPI
provider_slug: yepapi
slug: yepapi-domain-security
source_filename: yepapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: false\n- host: api.yepapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:54:39 2027 GMT\n  hsts: false\ndomains:\n- domain: yepapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yepapi/security/yepapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SEO
- SERP
- Web Scraping
- AI Models
- Marketing
---
