---
api_specs:
- filename: quantstruct-app-api-openapi.yml
  format: yaml
  label: Quantstruct App API
  slug: quantstruct-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-app-api-openapi.yml
- filename: quantstruct-plant-api-openapi.yml
  format: yaml
  label: Quantstruct Plant API
  slug: quantstruct-plant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-plant-api-openapi.yml
- filename: quantstruct-user-api-openapi.yml
  format: yaml
  label: Quantstruct User API
  slug: quantstruct-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantstruct/openapi/quantstruct-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quantstruct.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 19:24:39 2027 GMT
  host: quantstruct.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantstruct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantstruct, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Quantstruct
provider_slug: quantstruct
slug: quantstruct-domain-security
source_filename: quantstruct-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantstruct.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:24:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quantstruct.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantstruct/security/quantstruct-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Robotics
- Hospitality
- Housekeeping
- Laundry
- Automation
- IoT
---
