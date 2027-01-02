---
api_specs:
- filename: nine-fives-attenuator-api-openapi.yml
  format: yaml
  label: Nine Fives Attenuator API
  slug: nine-fives-attenuator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nine-fives/openapi/nine-fives-attenuator-api-openapi.yml
- filename: nine-fives-firmware-api-openapi.yml
  format: yaml
  label: Nine Fives Firmware API
  slug: nine-fives-firmware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nine-fives/openapi/nine-fives-firmware-api-openapi.yml
- filename: nine-fives-network-api-openapi.yml
  format: yaml
  label: Nine Fives Network API
  slug: nine-fives-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nine-fives/openapi/nine-fives-network-api-openapi.yml
- filename: nine-fives-switch-api-openapi.yml
  format: yaml
  label: Nine Fives Switch API
  slug: nine-fives-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nine-fives/openapi/nine-fives-switch-api-openapi.yml
- filename: nine-fives-system-api-openapi.yml
  format: yaml
  label: Nine Fives System API
  slug: nine-fives-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nine-fives/openapi/nine-fives-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ninefives.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 30 15:41:01 2027 GMT
  host: ninefives.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Mar 12 12:31:15 2027 GMT
  host: docs.ninefives.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 192.168.0.95
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nine Fives Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nine Fives, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nine Fives
provider_slug: nine-fives
slug: nine-fives-domain-security
source_filename: nine-fives-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ninefives.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:41:01 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: docs.ninefives.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:31:15 2027 GMT\n  hsts: false\n- host: 192.168.0.95\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ninefives.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nine-fives/security/nine-fives-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- RF Test Equipment
- Test and Measurement
- Hardware
- IoT
- Instrumentation
- Automation
- Aerospace
- Attenuator
- RF Switch
- SCPI
---
