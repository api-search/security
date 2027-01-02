---
api_specs:
- filename: sex-offenders-api-sex-offenders-api-openapi.yml
  format: yaml
  label: Sex Offenders API Sex Offenders API
  slug: sex-offenders-api-sex-offenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sex-offenders-api/openapi/sex-offenders-api-sex-offenders-api-openapi.yml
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
  domain: crimeometer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 12:16:15 2027 GMT
  host: www.crimeometer.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 05:47:38 2027 GMT
  host: api.crimeometer.com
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
name: Sex Offenders API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sex Offenders API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sex Offenders API
provider_slug: sex-offenders-api
slug: sex-offenders-api-domain-security
source_filename: sex-offenders-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crimeometer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:16:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.crimeometer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 05:47:38 2027 GMT\n  hsts: null\ndomains:\n- domain: crimeometer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sex-offenders-api/security/sex-offenders-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sex Offenders
- Public Safety
- Crime
- Background Checks
- Criminal Justice
- Government Data
- Geospatial
- Real Estate
- Risk Management
- People Data
---
