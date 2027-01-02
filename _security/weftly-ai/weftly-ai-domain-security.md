---
api_specs:
- filename: weftly-ai-jobs-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Jobs API
  slug: weftly-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-jobs-api-openapi.yml
- filename: weftly-ai-sessions-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Sessions API
  slug: weftly-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-sessions-api-openapi.yml
- filename: weftly-ai-test-api-openapi.yml
  format: yaml
  label: Woven Record Media, Inc. Test API
  slug: weftly-ai-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weftly-ai/openapi/weftly-ai-test-api-openapi.yml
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
      - http/1.1
      target: api.weftly.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: weftly.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 03:02:29 2027 GMT
  host: weftly.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 16:45:09 2027 GMT
  host: api.weftly.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Woven Record Media, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Woven Record Media, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Woven Record Media, Inc.
provider_slug: weftly-ai
slug: weftly-ai-domain-security
source_filename: weftly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weftly.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:02:29 2027 GMT\n  hsts: false\n- host: api.weftly.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 16:45:09 2027 GMT\n  hsts: false\ndomains:\n- domain: weftly.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: api.weftly.ai\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/weftly-ai/security/weftly-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Video
- Transcription
- Artificial Intelligence
- Content Creation
- MCP
---
