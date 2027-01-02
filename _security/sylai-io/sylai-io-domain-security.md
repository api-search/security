---
api_specs:
- filename: sylai-io-guardrail-api-openapi.yml
  format: yaml
  label: Syl Guardian Guardrail API
  slug: sylai-io-guardrail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-guardrail-api-openapi.yml
- filename: sylai-io-ops-api-openapi.yml
  format: yaml
  label: Syl Guardian Ops API
  slug: sylai-io-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-ops-api-openapi.yml
- filename: sylai-io-uploads-api-openapi.yml
  format: yaml
  label: Syl Guardian Uploads API
  slug: sylai-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sylai-io/openapi/sylai-io-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sylai.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 07:36:35 2027 GMT
  host: sylai.io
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
- cert_expires: Feb 18 21:29:57 2027 GMT
  host: guardian.sylai.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Syl Guardian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Syl Guardian, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Syl Guardian
provider_slug: sylai-io
slug: sylai-io-domain-security
source_filename: sylai-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sylai.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:36:35 2027 GMT\n  hsts: null\n- host: guardian.sylai.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 21:29:57 2027 GMT\n  hsts: null\ndomains:\n- domain: sylai.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sylai-io/security/sylai-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Causal Inference
- AI Agents
- Guardrails
- MCP
- Advertising
- Analytics
---
