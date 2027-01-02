---
api_specs:
- filename: opensensors-analytics-api-openapi.yml
  format: yaml
  label: OpenSensors Analytics API
  slug: opensensors-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensensors/openapi/opensensors-analytics-api-openapi.yml
- filename: opensensors-authentication-api-openapi.yml
  format: yaml
  label: OpenSensors Authentication API
  slug: opensensors-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensensors/openapi/opensensors-authentication-api-openapi.yml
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
  domain: opensensors.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 17:25:11 2027 GMT
  host: opensensors.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 23:59:59 2027 GMT
  host: api.opensensors.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenSensors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenSensors, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenSensors
provider_slug: opensensors
slug: opensensors-domain-security
source_filename: opensensors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opensensors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:25:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.opensensors.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: opensensors.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opensensors/security/opensensors-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workplace Analytics
- Real Estate Tech
- IoT
- Data Analytics
---
