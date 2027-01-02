---
api_specs:
- filename: stackerscan-com-openapi-generated.yml
  format: yaml
  label: Stackerscan API
  slug: stackerscan-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackerscan-com/openapi/_ae-authored/stackerscan-com-openapi-generated.yml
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
  domain: stackerscan.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 17:27:27 2027 GMT
  host: www.stackerscan.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:46:40 2027 GMT
  host: dev.stackerscan.com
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
name: Stackerscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stackerscan, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stackerscan
provider_slug: stackerscan-com
slug: stackerscan-com-domain-security
source_filename: stackerscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stackerscan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:27:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.stackerscan.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:46:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stackerscan.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackerscan-com/security/stackerscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Precious Metals
- Portfolio Tracker
- Artificial Intelligence
- Finance
---
