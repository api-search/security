---
api_specs:
- filename: socialhook-openapi-generated.yml
  format: yaml
  label: Lead Lock Systems API
  slug: socialhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialhook/openapi/_ae-authored/socialhook-openapi-generated.yml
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
  domain: socialhook.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: socialhook.io
  https: false
  https_record:
    present: false
- host: api.socialhook.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lead Lock Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lead Lock Systems, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lead Lock Systems
provider_slug: socialhook
slug: socialhook-domain-security
source_filename: socialhook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialhook.io\n  https_record:\n    present: false\n  https: false\n- host: api.socialhook.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: socialhook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialhook/security/socialhook-domain-security.yml
summary_line: DMARC
tags:
- Company
- Webhook
- Social Media
- Integration
- Automation
---
