---
api_specs:
- filename: bullion-api-bullion-api-api-api-openapi.yml
  format: yaml
  label: Bullion API Bullion API API
  slug: bullion-api-bullion-api-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-bullion-api-api-api-openapi.yml
- filename: bullion-api-central-bank-gold-api-openapi.yml
  format: yaml
  label: Bullion API Central Bank Gold API
  slug: bullion-api-central-bank-gold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-central-bank-gold-api-openapi.yml
- filename: bullion-api-central-bank-reserves-api-openapi.yml
  format: yaml
  label: Bullion API Central Bank Reserves API
  slug: bullion-api-central-bank-reserves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-central-bank-reserves-api-openapi.yml
- filename: bullion-api-countries-api-openapi.yml
  format: yaml
  label: Bullion API Countries API
  slug: bullion-api-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-countries-api-openapi.yml
- filename: bullion-api-gold-api-openapi.yml
  format: yaml
  label: Bullion API Gold API
  slug: bullion-api-gold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-gold-api-openapi.yml
- filename: bullion-api-portfolio-api-openapi.yml
  format: yaml
  label: Bullion API Portfolio API
  slug: bullion-api-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-portfolio-api-openapi.yml
- filename: bullion-api-silver-api-openapi.yml
  format: yaml
  label: Bullion API Silver API
  slug: bullion-api-silver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bullion-api/openapi/bullion-api-silver-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bullionapi.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 23:22:14 2027 GMT
  host: bullionapi.dev
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  1 23:22:14 2027 GMT
  host: api.bullionapi.dev
  hsts: true
  hsts_max_age: 31536000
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
name: Bullion API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bullion API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bullion API
provider_slug: bullion-api
slug: bullion-api-domain-security
source_filename: bullion-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bullionapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bullionapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bullionapi.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bullion-api/security/bullion-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Gold
- Prices
- Finance
- Data
---
