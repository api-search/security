---
api_specs:
- filename: agnic-ai-api-reference-openapi-generated.yml
  format: yaml
  label: Agnic API Reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agnic-ai/openapi/_ae-authored/agnic-ai-api-reference-openapi-generated.yml
- filename: agnic-ai-core-openapi-generated.yml
  format: yaml
  label: Agnic core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agnic-ai/openapi/_ae-authored/agnic-ai-core-openapi-generated.yml
- filename: agnic-ai-x402-openapi-generated.yml
  format: yaml
  label: Agnic X402 API
  slug: x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agnic-ai/openapi/_ae-authored/agnic-ai-x402-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agnic.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 03:07:50 2027 GMT
  host: agnic.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 03:07:50 2027 GMT
  host: docs.agnic.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 15:55:17 2027 GMT
  host: api.agnic.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Agnic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agnic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agnic
provider_slug: agnic-ai
slug: agnic-ai-domain-security
source_filename: agnic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agnic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:07:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.agnic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:07:50 2027 GMT\n  hsts: null\n- host: api.agnic.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:55:17 2027 GMT\n  hsts: null\ndomains:\n- domain: agnic.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\
  \n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agnic-ai/security/agnic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent Wallet
- Payment Infrastructure
- AI Commerce
- Verifiable Credentials
- API Monetization
- Service Discovery
---
