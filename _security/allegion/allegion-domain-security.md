---
api_specs:
- filename: allegion-access-codes-api-openapi.yml
  format: yaml
  label: Allegion Access Codes API
  slug: allegion-access-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allegion/openapi/allegion-access-codes-api-openapi.yml
- filename: allegion-commands-api-openapi.yml
  format: yaml
  label: Allegion Commands API
  slug: allegion-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allegion/openapi/allegion-commands-api-openapi.yml
- filename: allegion-mobile-credentials-api-openapi.yml
  format: yaml
  label: Allegion Mobile Credentials API
  slug: allegion-mobile-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allegion/openapi/allegion-mobile-credentials-api-openapi.yml
- filename: allegion-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Allegion Webhook Subscriptions API
  slug: allegion-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allegion/openapi/allegion-webhook-subscriptions-api-openapi.yml
- filename: allegion-devices-api-openapi.yml
  format: yaml
  label: Allegion Devices API
  slug: allegion-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allegion/openapi/allegion-devices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: allegion.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - postman
  - stripe
  - twilio
hosts:
- cert_expires: Jan 21 19:39:15 2027 GMT
  host: www.allegion.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: developerapi.allegion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 21 19:41:37 2027 GMT
  host: developer.allegion.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Allegion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allegion, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Allegion
provider_slug: allegion
slug: allegion-domain-security
source_filename: allegion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.allegion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:39:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developerapi.allegion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.allegion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:41:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: allegion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - postman\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allegion/security/allegion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Access Control
- Smart Lock
- Smart Home
- Mobile Credentials
- Bluetooth
- BLE
- IoT
- Security
- Webhook
- OAuth
- Schlage
- Von Duprin
- ENGAGE
- Authentication
---
