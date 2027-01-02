---
api_specs:
- filename: call4-me-balance-api-openapi.yml
  format: yaml
  label: call4me Balance API
  slug: call4-me-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-balance-api-openapi.yml
- filename: call4-me-call4me-api-api-openapi.yml
  format: yaml
  label: call4me Call4me API
  slug: call4-me-call4me-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-call4me-api-api-openapi.yml
- filename: call4-me-calls-api-openapi.yml
  format: yaml
  label: call4me Calls API
  slug: call4-me-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-calls-api-openapi.yml
- filename: call4-me-numbers-api-openapi.yml
  format: yaml
  label: call4me Numbers API
  slug: call4-me-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-numbers-api-openapi.yml
- filename: call4-me-profile-api-openapi.yml
  format: yaml
  label: call4me Profile API
  slug: call4-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-profile-api-openapi.yml
- filename: call4-me-requirements-api-openapi.yml
  format: yaml
  label: call4me Requirements API
  slug: call4-me-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-requirements-api-openapi.yml
- filename: call4-me-scheduled-calls-api-openapi.yml
  format: yaml
  label: call4me Scheduled Calls API
  slug: call4-me-scheduled-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-scheduled-calls-api-openapi.yml
- filename: call4-me-x402-api-openapi.yml
  format: yaml
  label: call4me X402 API
  slug: call4-me-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/call4-me/openapi/call4-me-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: call4.me
    published: true
  dnssec: true
  dnssec_validated: true
  domain: call4.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 05:49:31 2027 GMT
  host: call4.me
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
name: call4me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for call4me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: call4me
provider_slug: call4-me
slug: call4-me-domain-security
source_filename: call4-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: call4.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:49:31 2027 GMT\n  hsts: false\ndomains:\n- domain: call4.me\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: call4.me\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/call4-me/security/call4-me-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Telephony
- Automation
- Software-as-a-Service
- Call4me
---
