---
api_specs:
- filename: dreameros-app-openapi-generated.yml
  format: yaml
  label: DreamerOS API
  slug: dreameros-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreameros-app/openapi/_ae-authored/dreameros-app-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dreameros.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 12:15:59 2027 GMT
  host: dreameros.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:55:23 2027 GMT
  host: api.dreameros.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DreamerOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DreamerOS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: DreamerOS
provider_slug: dreameros-app
slug: dreameros-app-domain-security
source_filename: dreameros-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dreameros.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:15:59 2027 GMT\n  hsts: false\n- host: api.dreameros.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:55:23 2027 GMT\n  hsts: null\ndomains:\n- domain: dreameros.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dreameros-app/security/dreameros-app-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- AI verification
- AI Memory
- AI Operating System
- Developer Tools
---
