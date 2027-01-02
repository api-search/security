---
api_specs:
- filename: gysm-io-blueprint-api-openapi.yml
  format: yaml
  label: GYSM Blueprint API
  slug: gysm-io-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gysm-io/openapi/gysm-io-blueprint-api-openapi.yml
- filename: gysm-io-generate-api-openapi.yml
  format: yaml
  label: GYSM Generate API
  slug: gysm-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gysm-io/openapi/gysm-io-generate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gysm.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:41:19 2027 GMT
  host: gysm.io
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
name: GYSM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GYSM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GYSM
provider_slug: gysm-io
slug: gysm-io-domain-security
source_filename: gysm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gysm.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:41:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gysm.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gysm-io/security/gysm-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI App Builder
- No-Code
- Website Builder
- E-Commerce
- Online Store
- MCP
- Generative AI
- Agent-Native
---
