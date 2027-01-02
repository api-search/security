---
api_specs:
- filename: scrapefield-com-account-api-openapi.yml
  format: yaml
  label: scrapefield-com Account API
  slug: scrapefield-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-account-api-openapi.yml
- filename: scrapefield-com-catalogue-api-openapi.yml
  format: yaml
  label: scrapefield-com Catalogue API
  slug: scrapefield-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-catalogue-api-openapi.yml
- filename: scrapefield-com-google-maps-api-openapi.yml
  format: yaml
  label: scrapefield-com Google Maps API
  slug: scrapefield-com-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-google-maps-api-openapi.yml
- filename: scrapefield-com-instagram-api-openapi.yml
  format: yaml
  label: scrapefield-com Instagram API
  slug: scrapefield-com-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-instagram-api-openapi.yml
- filename: scrapefield-com-tiktok-api-openapi.yml
  format: yaml
  label: scrapefield-com Tik Tok API
  slug: scrapefield-com-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-tiktok-api-openapi.yml
- filename: scrapefield-com-x-api-openapi.yml
  format: yaml
  label: scrapefield-com X API
  slug: scrapefield-com-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-x-api-openapi.yml
- filename: scrapefield-com-linked-in-api-openapi.yml
  format: yaml
  label: scrapefield-com Linked In API
  slug: scrapefield-com-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapefield-com/openapi/scrapefield-com-linked-in-api-openapi.yml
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
  domain: scrapefield.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 16:46:29 2027 GMT
  host: scrapefield.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 15:28:39 2027 GMT
  host: api.scrapefield.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: scrapefield-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for scrapefield-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: scrapefield-com
provider_slug: scrapefield-com
slug: scrapefield-com-domain-security
source_filename: scrapefield-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapefield.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:46:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.scrapefield.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:28:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scrapefield.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapefield-com/security/scrapefield-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Web Scraping
- Social Media
- Automation
---
