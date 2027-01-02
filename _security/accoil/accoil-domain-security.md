---
api_specs:
- filename: accoil-openapi-generated.yml
  format: yaml
  label: Accoil API
  slug: accoil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accoil/openapi/_ae-authored/accoil-openapi-generated.yml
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
  domain: accoil.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Jan 15 06:54:02 2027 GMT
  host: www.accoil.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 19:33:37 2027 GMT
  host: docs.accoil.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:12:52 2027 GMT
  host: developer.accoil.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Accoil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Accoil, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Accoil
provider_slug: accoil
slug: accoil-domain-security
source_filename: accoil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.accoil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:54:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.accoil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:33:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.accoil.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:12:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: accoil.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/accoil/security/accoil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Retention
- Expansion
- Customer Success
- Playbooks
- Analytics
---
