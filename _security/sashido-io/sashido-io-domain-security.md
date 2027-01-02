---
api_specs:
- filename: sashido-io-openapi-generated.yml
  format: yaml
  label: SashiDo API
  slug: sashido-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sashido-io/openapi/_ae-authored/sashido-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sashido.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- host: sashido.io
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SashiDo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SashiDo, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SashiDo
provider_slug: sashido-io
slug: sashido-io-domain-security
source_filename: sashido-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sashido.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sashido.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sashido-io/security/sashido-io-domain-security.yml
summary_line: DMARC
tags:
- Backend
- Platform
- API
- Cloud
- DeveloperTools
---
