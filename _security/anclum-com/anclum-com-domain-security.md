---
api_specs:
- filename: anclum-com-openapi-generated.yml
  format: yaml
  label: Anclum API
  slug: anclum-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anclum-com/openapi/_ae-authored/anclum-com-openapi-generated.yml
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
  domain: anclum.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: anclum.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Anclum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anclum, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Anclum
provider_slug: anclum-com
slug: anclum-com-domain-security
source_filename: anclum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anclum.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: anclum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anclum-com/security/anclum-com-domain-security.yml
summary_line: DMARC
tags:
- MCP
- Artificial Intelligence
- Tools
- Directory
- Open Source
- Community
---
