---
api_specs:
- filename: sendguard-ai-agent-signup-api-openapi.yml
  format: yaml
  label: SendGuard Agent signup API
  slug: sendguard-ai-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-agent-signup-api-openapi.yml
- filename: sendguard-ai-billing-api-openapi.yml
  format: yaml
  label: SendGuard Billing API
  slug: sendguard-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-billing-api-openapi.yml
- filename: sendguard-ai-preflight-api-openapi.yml
  format: yaml
  label: SendGuard Preflight API
  slug: sendguard-ai-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-preflight-api-openapi.yml
- filename: sendguard-ai-verification-api-openapi.yml
  format: yaml
  label: SendGuard Verification API
  slug: sendguard-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sendguard.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 04:53:17 2027 GMT
  host: sendguard.ai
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
- cert_expires: Jan 22 18:05:42 2027 GMT
  host: api.sendguard.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SendGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SendGuard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SendGuard
provider_slug: sendguard-ai
slug: sendguard-ai-domain-security
source_filename: sendguard-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sendguard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 04:53:17 2027 GMT\n  hsts: false\n- host: api.sendguard.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 18:05:42 2027 GMT\n  hsts: null\ndomains:\n- domain: sendguard.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendguard-ai/security/sendguard-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Email
- Pre‑send
- Decisions
---
