---
api_specs:
- filename: rategain-developer-portal-api-openapi.yml
  format: yaml
  label: RateGain Developer Portal API
  slug: rategain-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rategain/openapi/rategain-developer-portal-api-openapi.yml
- filename: rategain-our-products-api-openapi.yml
  format: yaml
  label: RateGain Our Products API
  slug: rategain-our-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rategain/openapi/rategain-our-products-api-openapi.yml
- filename: rategain-ultradirect-api-openapi.yml
  format: yaml
  label: RateGain Ultradirect API
  slug: rategain-ultradirect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rategain/openapi/rategain-ultradirect-api-openapi.yml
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
  domain: rategain.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 15 09:41:27 2027 GMT
  host: rategain.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 17:39:27 2027 GMT
  host: developer.rategain.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RateGain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RateGain, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RateGain
provider_slug: rategain
slug: rategain-domain-security
source_filename: rategain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rategain.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 09:41:27 2027 GMT\n  hsts: false\n- host: developer.rategain.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:39:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rategain.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rategain/security/rategain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hospitality
- Travel Tech
- Software-as-a-Service
- Revenue Management
---
