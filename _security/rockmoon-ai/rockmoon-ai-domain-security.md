---
api_specs:
- filename: rockmoon-ai-core-openapi-generated.yml
  format: yaml
  label: Rockmoon core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-core-openapi-generated.yml
- filename: rockmoon-ai-financials-openapi-generated.yml
  format: yaml
  label: Rockmoon financials API
  slug: financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-financials-openapi-generated.yml
- filename: rockmoon-ai-segments-openapi-generated.yml
  format: yaml
  label: Rockmoon segments API
  slug: segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockmoon-ai/openapi/_ae-authored/rockmoon-ai-segments-openapi-generated.yml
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
  domain: rockmoon.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 17:21:50 2027 GMT
  host: rockmoon.ai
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
- cert_expires: Mar 13 17:21:50 2027 GMT
  host: api.rockmoon.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rockmoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rockmoon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rockmoon
provider_slug: rockmoon-ai
slug: rockmoon-ai-domain-security
source_filename: rockmoon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rockmoon.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 17:21:50 2027 GMT\n  hsts: false\n- host: api.rockmoon.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 17:21:50 2027 GMT\n  hsts: false\ndomains:\n- domain: rockmoon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rockmoon-ai/security/rockmoon-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Data
- Artificial Intelligence
- MCP
- XBRL
- Audited
---
