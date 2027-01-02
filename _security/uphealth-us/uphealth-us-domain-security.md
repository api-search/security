---
api_specs:
- filename: uphealth-us-sandbox-api-openapi.yml
  format: yaml
  label: Uphealth Sandbox API
  slug: uphealth-us-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-sandbox-api-openapi.yml
- filename: uphealth-us-streams-api-openapi.yml
  format: yaml
  label: Uphealth Streams API
  slug: uphealth-us-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-streams-api-openapi.yml
- filename: uphealth-us-templates-api-openapi.yml
  format: yaml
  label: Uphealth Templates API
  slug: uphealth-us-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uphealth-us/openapi/uphealth-us-templates-api-openapi.yml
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
  domain: uphealth.us
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 08:56:39 2027 GMT
  host: uphealth.us
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 08:56:39 2027 GMT
  host: api.uphealth.us
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Uphealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uphealth, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Uphealth
provider_slug: uphealth-us
slug: uphealth-us-domain-security
source_filename: uphealth-us-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uphealth.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:56:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.uphealth.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:56:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: uphealth.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uphealth-us/security/uphealth-us-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Health
- Messaging
- Federal Data
- Healthcare
---
