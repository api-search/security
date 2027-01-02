---
api_specs:
- filename: tank-utility-authentication-api-openapi.yml
  format: yaml
  label: Tank Utility Authentication API
  slug: tank-utility-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tank-utility/openapi/tank-utility-authentication-api-openapi.yml
- filename: tank-utility-devices-api-openapi.yml
  format: yaml
  label: Tank Utility Devices API
  slug: tank-utility-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tank-utility/openapi/tank-utility-devices-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tankutility.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 20 17:17:16 2027 GMT
  host: tankutility.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 17:17:16 2027 GMT
  host: data.tankutility.com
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
name: Tank Utility Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tank Utility, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tank Utility
provider_slug: tank-utility
slug: tank-utility-domain-security
source_filename: tank-utility-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tankutility.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:17:16 2027 GMT\n  hsts: false\n- host: data.tankutility.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:17:16 2027 GMT\n  hsts: null\ndomains:\n- domain: tankutility.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tank-utility/security/tank-utility-domain-security.yml
summary_line: TLSv1.3
tags:
- Propane
- Tank Monitoring
- IoT
- Fuel Delivery
- Telemetry
- Energy
- Sensors
- Company
---
