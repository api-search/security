---
api_specs:
- filename: mashvisor-investment-analysis-api-openapi.yml
  format: yaml
  label: Mashvisor Investment Analysis API
  slug: mashvisor-investment-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mashvisor/openapi/mashvisor-investment-analysis-api-openapi.yml
- filename: mashvisor-property-info-api-openapi.yml
  format: yaml
  label: Mashvisor Property Info API
  slug: mashvisor-property-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mashvisor/openapi/mashvisor-property-info-api-openapi.yml
- filename: mashvisor-rental-rates-api-openapi.yml
  format: yaml
  label: Mashvisor Rental Rates API
  slug: mashvisor-rental-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mashvisor/openapi/mashvisor-rental-rates-api-openapi.yml
- filename: mashvisor-search-api-openapi.yml
  format: yaml
  label: Mashvisor Search API
  slug: mashvisor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mashvisor/openapi/mashvisor-search-api-openapi.yml
- filename: mashvisor-trends-api-openapi.yml
  format: yaml
  label: Mashvisor Trends API
  slug: mashvisor-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mashvisor/openapi/mashvisor-trends-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mashvisor.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Mar 11 12:31:56 2027 GMT
  host: mashvisor.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:33:54 2027 GMT
  host: www.mashvisor.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:33:54 2027 GMT
  host: api.mashvisor.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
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
name: Mashvisor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mashvisor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mashvisor
provider_slug: mashvisor
slug: mashvisor-domain-security
source_filename: mashvisor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mashvisor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 12:31:56 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: www.mashvisor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:33:54 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: api.mashvisor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:33:54 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: mashvisor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mashvisor/security/mashvisor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Real Estate
- Property Data
- Analytics
- Rentals
- Airbnb
- Investment
- MLS
- Housing
---
