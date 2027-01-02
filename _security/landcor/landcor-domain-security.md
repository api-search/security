---
api_specs:
- filename: landcor-avm-summary-api-openapi.yml
  format: yaml
  label: Landcor Data AVM Summary API
  slug: landcor-avm-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landcor/openapi/landcor-avm-summary-api-openapi.yml
- filename: landcor-comparables-api-openapi.yml
  format: yaml
  label: Landcor Data Comparables API
  slug: landcor-comparables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landcor/openapi/landcor-comparables-api-openapi.yml
- filename: landcor-health-api-openapi.yml
  format: yaml
  label: Landcor Data Health API
  slug: landcor-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landcor/openapi/landcor-health-api-openapi.yml
- filename: landcor-property-api-openapi.yml
  format: yaml
  label: Landcor Data Property API
  slug: landcor-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landcor/openapi/landcor-property-api-openapi.yml
- filename: landcor-valuation-api-openapi.yml
  format: yaml
  label: Landcor Data Valuation API
  slug: landcor-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landcor/openapi/landcor-valuation-api-openapi.yml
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
  domain: landcor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 11 20:36:15 2027 GMT
  host: www.landcor.com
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
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.landcor.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Landcor Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landcor Data, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Landcor Data
provider_slug: landcor
slug: landcor-domain-security
source_filename: landcor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.landcor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 20:36:15 2027 GMT\n  hsts: false\n- host: api.landcor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: landcor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landcor/security/landcor-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Canada
- Valuation
- AVM
- Property Records
- Title
- Land Registry
- Mortgage
- PropTech
- Property Data
---
