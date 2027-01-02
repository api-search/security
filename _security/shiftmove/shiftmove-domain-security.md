---
api_specs:
- filename: shiftmove-custom-fields-api-openapi.yml
  format: yaml
  label: Shiftmove Custom fields API
  slug: shiftmove-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-custom-fields-api-openapi.yml
- filename: shiftmove-driver-assignments-api-openapi.yml
  format: yaml
  label: Shiftmove Driver assignments API
  slug: shiftmove-driver-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-driver-assignments-api-openapi.yml
- filename: shiftmove-drivers-api-openapi.yml
  format: yaml
  label: Shiftmove Drivers API
  slug: shiftmove-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-drivers-api-openapi.yml
- filename: shiftmove-invoices-api-openapi.yml
  format: yaml
  label: Shiftmove Invoices API
  slug: shiftmove-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-invoices-api-openapi.yml
- filename: shiftmove-organizations-api-openapi.yml
  format: yaml
  label: Shiftmove Organizations API
  slug: shiftmove-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-organizations-api-openapi.yml
- filename: shiftmove-vehicle-assignments-api-openapi.yml
  format: yaml
  label: Shiftmove Vehicle assignments API
  slug: shiftmove-vehicle-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-vehicle-assignments-api-openapi.yml
- filename: shiftmove-vehicle-financing-api-openapi.yml
  format: yaml
  label: Shiftmove Vehicle financing API
  slug: shiftmove-vehicle-financing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-vehicle-financing-api-openapi.yml
- filename: shiftmove-vehicle-license-plates-api-openapi.yml
  format: yaml
  label: Shiftmove Vehicle license plates API
  slug: shiftmove-vehicle-license-plates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-vehicle-license-plates-api-openapi.yml
- filename: shiftmove-vehicle-usages-api-openapi.yml
  format: yaml
  label: Shiftmove Vehicle usages API
  slug: shiftmove-vehicle-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-vehicle-usages-api-openapi.yml
- filename: shiftmove-vehicles-api-openapi.yml
  format: yaml
  label: Shiftmove Vehicles API
  slug: shiftmove-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shiftmove/openapi/shiftmove-vehicles-api-openapi.yml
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
  domain: avrios.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: developers.avrios.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.avrios.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Shiftmove Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shiftmove, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shiftmove
provider_slug: shiftmove
slug: shiftmove-domain-security
source_filename: shiftmove-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.avrios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: api.avrios.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: avrios.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shiftmove/security/shiftmove-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fleet Management
- Mobility
- Automotive
- Telematics
- Vehicles
- Fleet API
- Software-as-a-Service
---
