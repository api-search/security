---
api_specs:
- filename: spmos-ai-health-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Health API
  slug: spmos-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-health-api-openapi.yml
- filename: spmos-ai-livez-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Livez API
  slug: spmos-ai-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-livez-api-openapi.yml
- filename: spmos-ai-messages-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Messages API
  slug: spmos-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-messages-api-openapi.yml
- filename: spmos-ai-readyz-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Readyz API
  slug: spmos-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-readyz-api-openapi.yml
- filename: spmos-ai-responses-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Responses API
  slug: spmos-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-responses-api-openapi.yml
- filename: spmos-ai-spm-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Spm API
  slug: spmos-ai-spm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-spm-api-openapi.yml
- filename: spmos-ai-well-known-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. .well Known API
  slug: spmos-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-well-known-api-openapi.yml
- filename: spmos-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Veridical Tech, Inc. Chat Completions API
  slug: spmos-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spmos-ai/openapi/spmos-ai-chat-completions-api-openapi.yml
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
  domain: spmos.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 15:20:35 2027 GMT
  host: spmos.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  8 14:33:50 2027 GMT
  host: docs.spmos.ai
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
- cert_expires: Mar  7 21:05:55 2027 GMT
  host: api.spmos.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Veridical Tech, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veridical Tech, Inc., probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Veridical Tech, Inc.
provider_slug: spmos-ai
slug: spmos-ai-domain-security
source_filename: spmos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spmos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:20:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.spmos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:33:50 2027 GMT\n  hsts: false\n- host: api.spmos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 21:05:55 2027 GMT\n  hsts: null\ndomains:\n- domain: spmos.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spmos-ai/security/spmos-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Governance
- Enterprise
- Long Term
---
