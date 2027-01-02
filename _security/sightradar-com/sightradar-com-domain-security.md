---
api_specs:
- filename: sightradar-com-api-keys-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API API Keys API
  slug: sightradar-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-api-keys-api-openapi.yml
- filename: sightradar-com-batch-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Batch API
  slug: sightradar-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-batch-api-openapi.yml
- filename: sightradar-com-collections-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Collections API
  slug: sightradar-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-collections-api-openapi.yml
- filename: sightradar-com-faces-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Faces API
  slug: sightradar-com-faces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-faces-api-openapi.yml
- filename: sightradar-com-health-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Health API
  slug: sightradar-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-health-api-openapi.yml
- filename: sightradar-com-profile-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Profile API
  slug: sightradar-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-profile-api-openapi.yml
- filename: sightradar-com-selfies-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Selfies API
  slug: sightradar-com-selfies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-selfies-api-openapi.yml
- filename: sightradar-com-wallet-usage-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Wallet & Usage API
  slug: sightradar-com-wallet-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-wallet-usage-api-openapi.yml
- filename: sightradar-com-webhooks-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Webhooks API
  slug: sightradar-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-webhooks-api-openapi.yml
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
  domain: sightradar.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 21 13:13:41 2027 GMT
  host: sightradar.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 12:55:55 2027 GMT
  host: api.sightradar.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SightRadar Face Recognition API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SightRadar Face Recognition API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SightRadar Face Recognition API
provider_slug: sightradar-com
slug: sightradar-com-domain-security
source_filename: sightradar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sightradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sightradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 12:55:55 2027 GMT\n  hsts: null\ndomains:\n- domain: sightradar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sightradar-com/security/sightradar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Face Recognition
- Artificial Intelligence
- Computer Vision
- Photo Search
- Verification
- Pricing
---
