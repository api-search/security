---
api_specs:
- filename: clearancesearchengine-com-openapi-generated.yml
  format: yaml
  label: CASE API
  slug: clearancesearchengine-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearancesearchengine-com/openapi/_ae-authored/clearancesearchengine-com-openapi-generated.yml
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
  domain: clearancesearchengine.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 06:01:58 2027 GMT
  host: clearancesearchengine.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 22:49:03 2027 GMT
  host: www.clearancesearchengine.com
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
name: CASE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CASE, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: CASE
provider_slug: clearancesearchengine-com
slug: clearancesearchengine-com-domain-security
source_filename: clearancesearchengine-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearancesearchengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:01:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.clearancesearchengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 22:49:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: clearancesearchengine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearancesearchengine-com/security/clearancesearchengine-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security Clearance
- Legal Research
- Knowledge Base
---
