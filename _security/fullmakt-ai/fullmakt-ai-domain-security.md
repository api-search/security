---
api_specs:
- filename: fullmakt-ai-openapi-generated.yml
  format: yaml
  label: Fullmakt API
  slug: fullmakt-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullmakt-ai/openapi/_ae-authored/fullmakt-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: fullmakt.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: fullmakt.ai
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fullmakt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fullmakt, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Fullmakt
provider_slug: fullmakt-ai
slug: fullmakt-ai-domain-security
source_filename: fullmakt-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fullmakt.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fullmakt.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fullmakt-ai/security/fullmakt-ai-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Artificial Intelligence
- Security
- Credential Broker
- API Management
- Software-as-a-Service
---
