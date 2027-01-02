---
api_specs:
- filename: hologram-cellular-links-api-openapi.yml
  format: yaml
  label: Hologram Cellular Links API
  slug: hologram-cellular-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-cellular-links-api-openapi.yml
- filename: hologram-devices-api-openapi.yml
  format: yaml
  label: Hologram Devices API
  slug: hologram-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-devices-api-openapi.yml
- filename: hologram-messaging-api-openapi.yml
  format: yaml
  label: Hologram Messaging API
  slug: hologram-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-messaging-api-openapi.yml
- filename: hologram-plans-api-openapi.yml
  format: yaml
  label: Hologram Plans API
  slug: hologram-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-plans-api-openapi.yml
- filename: hologram-sms-api-openapi.yml
  format: yaml
  label: Hologram SMS API
  slug: hologram-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-sms-api-openapi.yml
- filename: hologram-tags-api-openapi.yml
  format: yaml
  label: Hologram Tags API
  slug: hologram-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-tags-api-openapi.yml
- filename: hologram-usage-api-openapi.yml
  format: yaml
  label: Hologram Usage API
  slug: hologram-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-usage-api-openapi.yml
- filename: hologram-webhooks-api-openapi.yml
  format: yaml
  label: Hologram Webhooks API
  slug: hologram-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hologram/openapi/hologram-webhooks-api-openapi.yml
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
  domain: hologram.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - openai
hosts:
- cert_expires: May  4 23:59:59 2027 GMT
  host: www.hologram.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 10:48:50 2027 GMT
  host: docs.hologram.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: dashboard.hologram.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hologram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hologram, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hologram
provider_slug: hologram
slug: hologram-domain-security
source_filename: hologram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hologram.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: false\n- host: docs.hologram.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 10:48:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dashboard.hologram.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hologram.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hologram/security/hologram-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Cellular
- Connectivity
- SIM
- M2M
- Machine-to-Machine
---
