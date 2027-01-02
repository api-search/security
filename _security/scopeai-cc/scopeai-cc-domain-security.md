---
api_specs:
- filename: scopeai-cc-account-api-openapi.yml
  format: yaml
  label: ScopeAI Account API
  slug: scopeai-cc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-account-api-openapi.yml
- filename: scopeai-cc-agents-api-openapi.yml
  format: yaml
  label: ScopeAI Agents API
  slug: scopeai-cc-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-agents-api-openapi.yml
- filename: scopeai-cc-geo-api-openapi.yml
  format: yaml
  label: ScopeAI Geo API
  slug: scopeai-cc-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scopeai-cc/openapi/scopeai-cc-geo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scopeai.cc
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 05:57:57 2027 GMT
  host: scopeai.cc
  hsts: false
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
name: ScopeAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScopeAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ScopeAI
provider_slug: scopeai-cc
slug: scopeai-cc-domain-security
source_filename: scopeai-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scopeai.cc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 05:57:57 2027 GMT\n  hsts: false\ndomains:\n- domain: scopeai.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scopeai-cc/security/scopeai-cc-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Aggregator
- Real-Time
- Analytics
- Platform
---
