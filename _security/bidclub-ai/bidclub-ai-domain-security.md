---
api_specs:
- filename: bidclub-ai-dl-api-openapi.yml
  format: yaml
  label: BidClub Dl API
  slug: bidclub-ai-dl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-dl-api-openapi.yml
- filename: bidclub-ai-episodes-api-openapi.yml
  format: yaml
  label: BidClub Episodes API
  slug: bidclub-ai-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-episodes-api-openapi.yml
- filename: bidclub-ai-feed-index-api-openapi.yml
  format: yaml
  label: BidClub Feed Index API
  slug: bidclub-ai-feed-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-feed-index-api-openapi.yml
- filename: bidclub-ai-pitch-api-openapi.yml
  format: yaml
  label: BidClub Pitch API
  slug: bidclub-ai-pitch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-pitch-api-openapi.yml
- filename: bidclub-ai-search-api-openapi.yml
  format: yaml
  label: BidClub Search API
  slug: bidclub-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-search-api-openapi.yml
- filename: bidclub-ai-shows-api-openapi.yml
  format: yaml
  label: BidClub Shows API
  slug: bidclub-ai-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidclub-ai/openapi/bidclub-ai-shows-api-openapi.yml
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
  domain: bidclub.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 07:55:04 2027 GMT
  host: bidclub.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BidClub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BidClub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BidClub
provider_slug: bidclub-ai
slug: bidclub-ai-domain-security
source_filename: bidclub-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bidclub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bidclub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bidclub-ai/security/bidclub-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Investment
- Podcasts
- Research
---
