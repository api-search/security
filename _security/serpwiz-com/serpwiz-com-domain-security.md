---
api_specs:
- filename: serpwiz-com-account-api-openapi.yml
  format: yaml
  label: SerpWiz Account API
  slug: serpwiz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-account-api-openapi.yml
- filename: serpwiz-com-batches-api-openapi.yml
  format: yaml
  label: SerpWiz Batches API
  slug: serpwiz-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-batches-api-openapi.yml
- filename: serpwiz-com-google-api-openapi.yml
  format: yaml
  label: SerpWiz Google API
  slug: serpwiz-com-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-api-openapi.yml
- filename: serpwiz-com-rank-tracker-api-openapi.yml
  format: yaml
  label: SerpWiz Rank Tracker API
  slug: serpwiz-com-rank-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-tracker-api-openapi.yml
- filename: serpwiz-com-google-maps-api-openapi.yml
  format: yaml
  label: SerpWiz Google Maps API
  slug: serpwiz-com-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-maps-api-openapi.yml
- filename: serpwiz-com-google-search-api-openapi.yml
  format: yaml
  label: SerpWiz Google Search API
  slug: serpwiz-com-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-search-api-openapi.yml
- filename: serpwiz-com-payments-api-openapi.yml
  format: yaml
  label: SerpWiz Payments API
  slug: serpwiz-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-payments-api-openapi.yml
- filename: serpwiz-com-rank-api-openapi.yml
  format: yaml
  label: SerpWiz Rank API
  slug: serpwiz-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: serpwiz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 02:46:41 2027 GMT
  host: serpwiz.com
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
- cert_expires: Mar 14 03:55:44 2027 GMT
  host: api.serpwiz.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SerpWiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SerpWiz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SerpWiz
provider_slug: serpwiz-com
slug: serpwiz-com-domain-security
source_filename: serpwiz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serpwiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:46:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.serpwiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 03:55:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: serpwiz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serpwiz-com/security/serpwiz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Google
- Real-Time
- SERP
- Search API
- Maps API
- Real‑time Data
- Developer Tools
- AI Agents
- Pricing
---
