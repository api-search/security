---
api_specs:
- filename: moxion-power-co-device-faults-api-openapi.yml
  format: yaml
  label: Moxion Power Co Device Faults API
  slug: moxion-power-co-device-faults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-device-faults-api-openapi.yml
- filename: moxion-power-co-device-location-api-openapi.yml
  format: yaml
  label: Moxion Power Co Device Location API
  slug: moxion-power-co-device-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-device-location-api-openapi.yml
- filename: moxion-power-co-device-metrics-api-openapi.yml
  format: yaml
  label: Moxion Power Co Device Metrics API
  slug: moxion-power-co-device-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-device-metrics-api-openapi.yml
- filename: moxion-power-co-devices-api-openapi.yml
  format: yaml
  label: Moxion Power Co Devices API
  slug: moxion-power-co-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-devices-api-openapi.yml
- filename: moxion-power-co-fleet-snapshot-aemp-api-openapi.yml
  format: yaml
  label: Moxion Power Co Fleet Snapshot (AEMP) API
  slug: moxion-power-co-fleet-snapshot-aemp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-fleet-snapshot-aemp-api-openapi.yml
- filename: moxion-power-co-organizations-api-openapi.yml
  format: yaml
  label: Moxion Power Co Organizations API
  slug: moxion-power-co-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxion-power-co/openapi/moxion-power-co-organizations-api-openapi.yml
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
  domain: moxionpower.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
hosts:
- host: www.moxionpower.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- cert_expires: Jan 30 14:52:35 2027 GMT
  host: developer.moxionpower.com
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
- host: api.moxionpower.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Moxion Power Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moxion Power Co, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Moxion Power Co
provider_slug: moxion-power-co
slug: moxion-power-co-domain-security
source_filename: moxion-power-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moxionpower.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: developer.moxionpower.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:52:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.moxionpower.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: moxionpower.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moxion-power-co/security/moxion-power-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy Storage
- Mobile Power
- Battery
- Telemetry
- IoT
- Fleet Management
- Clean Energy
- Construction
- Device Metrics
- Defunct
---
