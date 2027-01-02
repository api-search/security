---
api_specs:
- filename: clear-capital-openapi.yml
  format: yaml
  label: Clear Capital ClearAVM / Valuation API
  slug: clearavm-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clear-capital/openapi/_original/clear-capital-openapi.yml
- filename: clear-capital-openapi.yml
  format: yaml
  label: Clear Capital Property Data API
  slug: property-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clear-capital/openapi/_original/clear-capital-openapi.yml
- filename: clear-capital-openapi.yml
  format: yaml
  label: Clear Capital Comparables (Comps) API
  slug: comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clear-capital/openapi/_original/clear-capital-openapi.yml
- filename: clear-capital-openapi.yml
  format: yaml
  label: Clear Capital Appraisal & Orders API
  slug: appraisal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clear-capital/openapi/_original/clear-capital-openapi.yml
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
  domain: clearcapital.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: May 28 23:59:59 2027 GMT
  host: www.clearcapital.com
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
- cert_expires: May  9 23:59:59 2027 GMT
  host: api.clearcapital.com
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
name: Clear Capital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clear Capital, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clear Capital
provider_slug: clear-capital
slug: clear-capital-domain-security
source_filename: clear-capital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clearcapital.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.clearcapital.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clearcapital.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clear-capital/security/clear-capital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Data
- Valuation
- AVM
- Appraisal
- Mortgage
---
