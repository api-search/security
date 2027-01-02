---
api_specs:
- filename: quetzal-chat-api-openapi.yml
  format: yaml
  label: Quetzal Chat API
  slug: quetzal-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quetzal/openapi/quetzal-chat-api-openapi.yml
- filename: quetzal-translate-api-openapi.yml
  format: yaml
  label: Quetzal Translate API
  slug: quetzal-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quetzal/openapi/quetzal-translate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getquetzal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: getquetzal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quetzal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quetzal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quetzal
provider_slug: quetzal
slug: quetzal-domain-security
source_filename: quetzal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getquetzal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: getquetzal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quetzal/security/quetzal-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Localization
- Internationalization
- Translation
- Artificial Intelligence
- Developer Tools
- GitHub
---
