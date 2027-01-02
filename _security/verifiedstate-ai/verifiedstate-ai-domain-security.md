---
api_specs:
- filename: verifiedstate-ai-memory-api-openapi.yml
  format: yaml
  label: VerifiedState Memory API
  slug: verifiedstate-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-memory-api-openapi.yml
- filename: verifiedstate-ai-observability-api-openapi.yml
  format: yaml
  label: VerifiedState Observability API
  slug: verifiedstate-ai-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-observability-api-openapi.yml
- filename: verifiedstate-ai-verification-api-openapi.yml
  format: yaml
  label: VerifiedState Verification API
  slug: verifiedstate-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-verification-api-openapi.yml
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
  domain: verifiedstate.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 15:21:23 2027 GMT
  host: verifiedstate.ai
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
- cert_expires: Feb 23 15:21:23 2027 GMT
  host: api.verifiedstate.ai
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
name: VerifiedState Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VerifiedState, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VerifiedState
provider_slug: verifiedstate-ai
slug: verifiedstate-ai-domain-security
source_filename: verifiedstate-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifiedstate.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:21:23 2027 GMT\n  hsts: null\n- host: api.verifiedstate.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:21:23 2027 GMT\n  hsts: null\ndomains:\n- domain: verifiedstate.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifiedstate-ai/security/verifiedstate-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Platform
- State Management
- Agents
- Trusted Data
---
