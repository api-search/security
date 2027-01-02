---
api_specs:
- filename: intelex-openapi-generated.yml
  format: yaml
  label: Intelex API
  slug: intelex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelex/openapi/_ae-authored/intelex-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: intelex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 11:57:11 2027 GMT
  host: www.intelex.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 04:11:18 2027 GMT
  host: developers.intelex.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Intelex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intelex, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Intelex
provider_slug: intelex
slug: intelex-domain-security
source_filename: intelex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.intelex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:57:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.intelex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 04:11:18 2027 GMT\n  hsts: false\ndomains:\n- domain: intelex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelex/security/intelex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- EHS
- Quality Management
- Software
- Compliance
- ESG
---
