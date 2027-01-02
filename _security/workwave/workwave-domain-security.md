---
api_specs:
- filename: workwave-callback-api-openapi.yml
  format: yaml
  label: WorkWave Callback API
  slug: workwave-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-callback-api-openapi.yml
- filename: workwave-companies-api-openapi.yml
  format: yaml
  label: WorkWave Companies API
  slug: workwave-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-companies-api-openapi.yml
- filename: workwave-depots-api-openapi.yml
  format: yaml
  label: WorkWave Depots API
  slug: workwave-depots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-depots-api-openapi.yml
- filename: workwave-drivers-api-openapi.yml
  format: yaml
  label: WorkWave Drivers API
  slug: workwave-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-drivers-api-openapi.yml
- filename: workwave-gps-api-openapi.yml
  format: yaml
  label: WorkWave GPS API
  slug: workwave-gps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-gps-api-openapi.yml
- filename: workwave-orders-api-openapi.yml
  format: yaml
  label: WorkWave Orders API
  slug: workwave-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-orders-api-openapi.yml
- filename: workwave-regions-api-openapi.yml
  format: yaml
  label: WorkWave Regions API
  slug: workwave-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-regions-api-openapi.yml
- filename: workwave-routes-api-openapi.yml
  format: yaml
  label: WorkWave Routes API
  slug: workwave-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-routes-api-openapi.yml
- filename: workwave-territories-api-openapi.yml
  format: yaml
  label: WorkWave Territories API
  slug: workwave-territories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-territories-api-openapi.yml
- filename: workwave-validation-api-openapi.yml
  format: yaml
  label: WorkWave Validation API
  slug: workwave-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-validation-api-openapi.yml
- filename: workwave-vehicles-api-openapi.yml
  format: yaml
  label: WorkWave Vehicles API
  slug: workwave-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workwave/openapi/workwave-vehicles-api-openapi.yml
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
  domain: workwave.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 20:41:52 2027 GMT
  host: www.workwave.com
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
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: wwrm.workwave.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WorkWave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkWave, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WorkWave
provider_slug: workwave
slug: workwave-domain-security
source_filename: workwave-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workwave.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:41:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wwrm.workwave.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: workwave.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workwave/security/workwave-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Route Optimization
- Last Mile Delivery
- Fleet Management
- GPS Tracking
- Logistics
---
