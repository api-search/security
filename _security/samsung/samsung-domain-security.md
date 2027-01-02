---
api_specs:
- filename: samsung-apps-api-openapi.yml
  format: yaml
  label: Samsung Apps API
  slug: samsung-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-apps-api-openapi.yml
- filename: samsung-devices-api-openapi.yml
  format: yaml
  label: Samsung Devices API
  slug: samsung-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-devices-api-openapi.yml
- filename: samsung-locations-api-openapi.yml
  format: yaml
  label: Samsung Locations API
  slug: samsung-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-locations-api-openapi.yml
- filename: samsung-rules-api-openapi.yml
  format: yaml
  label: Samsung Rules API
  slug: samsung-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-rules-api-openapi.yml
- filename: samsung-scenes-api-openapi.yml
  format: yaml
  label: Samsung Scenes API
  slug: samsung-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-scenes-api-openapi.yml
- filename: samsung-subscriptions-api-openapi.yml
  format: yaml
  label: Samsung Subscriptions API
  slug: samsung-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/samsung/openapi/samsung-subscriptions-api-openapi.yml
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
  domain: samsung.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: samsungknox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: developer.samsung.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: docs.samsungknox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: bixby.developer.samsung.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Samsung Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Samsung, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Samsung
provider_slug: samsung
slug: samsung-domain-security
source_filename: samsung-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.samsung.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.samsungknox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: false\n- host: bixby.developer.samsung.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: samsung.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: samsungknox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/samsung/security/samsung-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consumer Electronics
- Developer Platform
- IoT
- Mobile
- Smart Home
- Smart TV
- Wearables
---
