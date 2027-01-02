---
api_specs:
- filename: gray-swan-activity-api-openapi.yml
  format: yaml
  label: Gray Swan Activity API
  slug: gray-swan-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gray-swan/openapi/gray-swan-activity-api-openapi.yml
- filename: gray-swan-cygnal-api-openapi.yml
  format: yaml
  label: Gray Swan Cygnal API
  slug: gray-swan-cygnal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gray-swan/openapi/gray-swan-cygnal-api-openapi.yml
- filename: gray-swan-policies-api-openapi.yml
  format: yaml
  label: Gray Swan Policies API
  slug: gray-swan-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gray-swan/openapi/gray-swan-policies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: grayswan.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 25 21:52:43 2027 GMT
  host: www.grayswan.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 14:11:22 2027 GMT
  host: docs.grayswan.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 08:44:20 2027 GMT
  host: api.grayswan.ai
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
name: Gray Swan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gray Swan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gray Swan
provider_slug: gray-swan
slug: gray-swan-domain-security
source_filename: gray-swan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grayswan.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:52:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.grayswan.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:11:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.grayswan.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 08:44:20 2027 GMT\n  hsts: null\ndomains:\n- domain: grayswan.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n\
  \  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gray-swan/security/gray-swan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Security
- LLM Security
- Guardrails
- Red Teaming
- AI Governance
- Prompt Injection
- Model Safety
- API Security
---
