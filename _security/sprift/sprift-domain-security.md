---
api_specs:
- filename: sprift-home-api-openapi.yml
  format: yaml
  label: Sprift Home API
  slug: sprift-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-home-api-openapi.yml
- filename: sprift-insider-api-openapi.yml
  format: yaml
  label: Sprift Insider API
  slug: sprift-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-insider-api-openapi.yml
- filename: sprift-property-api-openapi.yml
  format: yaml
  label: Sprift Property API
  slug: sprift-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-property-api-openapi.yml
- filename: sprift-property-v2-api-openapi.yml
  format: yaml
  label: Sprift Property V2 API
  slug: sprift-property-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-property-v2-api-openapi.yml
- filename: sprift-search-api-openapi.yml
  format: yaml
  label: Sprift Search API
  slug: sprift-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-search-api-openapi.yml
- filename: sprift-share-api-openapi.yml
  format: yaml
  label: Sprift Share API
  slug: sprift-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-share-api-openapi.yml
- filename: sprift-user-api-openapi.yml
  format: yaml
  label: Sprift User API
  slug: sprift-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprift/openapi/sprift-user-api-openapi.yml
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
  domain: sprift.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: sprift.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sprift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sprift, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sprift
provider_slug: sprift
slug: sprift-domain-security
source_filename: sprift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sprift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sprift.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sprift/security/sprift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United Kingdom
- PropTech
- Property Data
- Property Listings
- Valuation
- AVM
- Land Registry
- Conveyancing
- Rentals
- Mortgage
---
