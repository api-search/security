---
api_specs:
- filename: smartwebchat-eu-api-openapi.json
  format: json
  label: Smartwebchat API API
  slug: smartwebchat-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartwebchat-eu/openapi/_original/smartwebchat-eu-api-openapi.json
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
  domain: smartwebchat.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 10:55:04 2027 GMT
  host: smartwebchat.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smartwebchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartwebchat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smartwebchat
provider_slug: smartwebchat-eu
slug: smartwebchat-eu-domain-security
source_filename: smartwebchat-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartwebchat.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 10:55:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smartwebchat.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartwebchat-eu/security/smartwebchat-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Chatbots
- Customer Service
- Multilingual
- Software-as-a-Service
---
