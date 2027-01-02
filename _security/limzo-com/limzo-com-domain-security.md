---
api_specs:
- filename: limzo-com-public-api-openapi.yml
  format: yaml
  label: Limzo Public API
  slug: limzo-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limzo-com/openapi/limzo-com-public-api-openapi.yml
- filename: limzo-com-s-api-openapi.yml
  format: yaml
  label: Limzo S API
  slug: limzo-com-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/limzo-com/openapi/limzo-com-s-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: limzo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 23 09:05:21 2027 GMT
  host: limzo.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Limzo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Limzo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Limzo
provider_slug: limzo-com
slug: limzo-com-domain-security
source_filename: limzo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: limzo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:05:21 2027 GMT\n  hsts: null\ndomains:\n- domain: limzo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/limzo-com/security/limzo-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telegram
- Bot
- Anti-Spam
- Group Analytics
---
