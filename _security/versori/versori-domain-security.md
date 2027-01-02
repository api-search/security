---
api_specs:
- filename: versori-platform-openapi.yml
  format: yaml
  label: Versori Platform API
  slug: versori-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versori/openapi/versori-platform-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: versori.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  9 11:16:42 2027 GMT
  host: versori.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 18:10:54 2027 GMT
  host: docs.versori.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 02:29:39 2027 GMT
  host: platform.versori.com
  hsts: true
  hsts_max_age: 7776000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Versori Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Versori, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Versori
provider_slug: versori
slug: versori-domain-security
source_filename: versori-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: versori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:16:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.versori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:10:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.versori.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:29:39 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\ndomains:\n- domain: versori.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/versori/security/versori-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Integration
- Artificial Intelligence
- Automation
- Platform
---
