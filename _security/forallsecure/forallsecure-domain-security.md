---
api_specs:
- filename: forallsecure-openapi-generated.yml
  format: yaml
  label: ForAllSecure API
  slug: forallsecure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forallsecure/openapi/_ae-authored/forallsecure-openapi-generated.yml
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
  domain: mayhem.security
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 12:15:55 2027 GMT
  host: mayhem.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 14:51:03 2027 GMT
  host: docs.mayhem.security
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ForAllSecure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ForAllSecure, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ForAllSecure
provider_slug: forallsecure
slug: forallsecure-domain-security
source_filename: forallsecure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mayhem.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mayhem.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:51:03 2027 GMT\n  hsts: false\ndomains:\n- domain: mayhem.security\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forallsecure/security/forallsecure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- API Testing
- Artificial Intelligence
- Automation
- Enterprise
---
