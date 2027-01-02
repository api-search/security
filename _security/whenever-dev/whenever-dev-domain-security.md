---
api_specs:
- filename: whenever-dev-openapi-generated.yml
  format: yaml
  label: Whenever API
  slug: whenever-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenever-dev/openapi/_ae-authored/whenever-dev-openapi-generated.yml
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
  domain: whenever.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 11:14:32 2027 GMT
  host: whenever.dev
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 11:17:43 2027 GMT
  host: www.whenever.dev
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Whenever Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whenever, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Whenever
provider_slug: whenever-dev
slug: whenever-dev-domain-security
source_filename: whenever-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whenever.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:14:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: www.whenever.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:17:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: whenever.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whenever-dev/security/whenever-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI workflow automation
- Integration
- Automation
- Developer Tools
---
