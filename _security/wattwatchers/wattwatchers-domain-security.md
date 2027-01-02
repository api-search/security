---
api_specs:
- filename: wattwatchers-devices-api-openapi.yml
  format: yaml
  label: Wattwatchers Devices API
  slug: wattwatchers-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-devices-api-openapi.yml
- filename: wattwatchers-long-energy-api-openapi.yml
  format: yaml
  label: Wattwatchers Long Energy API
  slug: wattwatchers-long-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-long-energy-api-openapi.yml
- filename: wattwatchers-modbus-api-openapi.yml
  format: yaml
  label: Wattwatchers Modbus API
  slug: wattwatchers-modbus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-modbus-api-openapi.yml
- filename: wattwatchers-short-energy-api-openapi.yml
  format: yaml
  label: Wattwatchers Short Energy API
  slug: wattwatchers-short-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattwatchers/openapi/wattwatchers-short-energy-api-openapi.yml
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
  domain: wattwatchers.com.au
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
- cert_expires: Mar 11 14:40:50 2027 GMT
  host: wattwatchers.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 03:51:31 2027 GMT
  host: docs.wattwatchers.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api-v3.wattwatchers.com.au
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wattwatchers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wattwatchers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wattwatchers
provider_slug: wattwatchers
slug: wattwatchers-domain-security
source_filename: wattwatchers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wattwatchers.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 14:40:50 2027 GMT\n  hsts: false\n- host: docs.wattwatchers.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 03:51:31 2027 GMT\n  hsts: false\n- host: api-v3.wattwatchers.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wattwatchers.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattwatchers/security/wattwatchers-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Smart Metering
- Energy Data
- IoT
- Solar
- DER
- Demand Response
---
