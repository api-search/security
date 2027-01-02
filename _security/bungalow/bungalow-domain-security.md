---
api_specs:
- filename: bungalow-applications-api-openapi.yml
  format: yaml
  label: Bungalow Applications API
  slug: bungalow-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bungalow/openapi/bungalow-applications-api-openapi.yml
- filename: bungalow-listings-api-openapi.yml
  format: yaml
  label: Bungalow Listings API
  slug: bungalow-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bungalow/openapi/bungalow-listings-api-openapi.yml
- filename: bungalow-markets-api-openapi.yml
  format: yaml
  label: Bungalow Markets API
  slug: bungalow-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bungalow/openapi/bungalow-markets-api-openapi.yml
- filename: bungalow-showings-api-openapi.yml
  format: yaml
  label: Bungalow Showings API
  slug: bungalow-showings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bungalow/openapi/bungalow-showings-api-openapi.yml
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
  domain: bungalow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - dropbox
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 29 17:52:07 2027 GMT
  host: bungalow.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: fieldstone.bungalow.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bungalow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bungalow, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bungalow
provider_slug: bungalow
slug: bungalow-domain-security
source_filename: bungalow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bungalow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: fieldstone.bungalow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bungalow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bungalow/security/bungalow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Residential Real Estate
- Rental Listings
- Property Management
- Co-Living
- Single-Family Rental
- Listings Syndication
- Housing
- PropTech
- Marketplace
---
