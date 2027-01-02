---
api_specs:
- filename: axle-energy-1-authentication-api-openapi.yml
  format: yaml
  label: Axle Energy 1. Authentication API
  slug: axle-energy-1-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-1-authentication-api-openapi.yml
- filename: axle-energy-2-meters-api-openapi.yml
  format: yaml
  label: Axle Energy 2. Meters API
  slug: axle-energy-2-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-2-meters-api-openapi.yml
- filename: axle-energy-3-sites-api-openapi.yml
  format: yaml
  label: Axle Energy 3. Sites API
  slug: axle-energy-3-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-3-sites-api-openapi.yml
- filename: axle-energy-4-assets-api-openapi.yml
  format: yaml
  label: Axle Energy 4. Assets API
  slug: axle-energy-4-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-4-assets-api-openapi.yml
- filename: axle-energy-5-data-api-openapi.yml
  format: yaml
  label: Axle Energy 5. Data API
  slug: axle-energy-5-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-5-data-api-openapi.yml
- filename: axle-energy-6-rewards-api-openapi.yml
  format: yaml
  label: Axle Energy 6. Rewards API
  slug: axle-energy-6-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-6-rewards-api-openapi.yml
- filename: axle-energy-7-validation-api-openapi.yml
  format: yaml
  label: Axle Energy 7. Validation API
  slug: axle-energy-7-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-7-validation-api-openapi.yml
- filename: axle-energy-8-examples-api-openapi.yml
  format: yaml
  label: Axle Energy 8. Examples API
  slug: axle-energy-8-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axle-energy/openapi/axle-energy-8-examples-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: axle.energy
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 09:11:10 2027 GMT
  host: www.axle.energy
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
- cert_expires: Feb 14 23:55:43 2027 GMT
  host: docs.axle.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 21:53:23 2027 GMT
  host: api.axle.energy
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Axle Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axle Energy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Axle Energy
provider_slug: axle-energy
slug: axle-energy-domain-security
source_filename: axle-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.axle.energy\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:11:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.axle.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:55:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.axle.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:53:23 2027 GMT\n  hsts: null\ndomains:\n- domain: axle.energy\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axle-energy/security/axle-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- Flexibility
- Virtual Power Plant
- Electric Vehicles
- Smart Charging
- Batteries
- Demand Response
- Grid
- Sustainability
---
