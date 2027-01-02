---
api_specs:
- filename: zindex-ai-account-api-openapi.yml
  format: yaml
  label: Zindex Account API
  slug: zindex-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-account-api-openapi.yml
- filename: zindex-ai-auth-api-openapi.yml
  format: yaml
  label: Zindex Auth API
  slug: zindex-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-auth-api-openapi.yml
- filename: zindex-ai-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Diagrams API
  slug: zindex-ai-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-diagrams-api-openapi.yml
- filename: zindex-ai-feedback-api-openapi.yml
  format: yaml
  label: Zindex Feedback API
  slug: zindex-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-feedback-api-openapi.yml
- filename: zindex-ai-published-diagrams-api-openapi.yml
  format: yaml
  label: Zindex Published diagrams API
  slug: zindex-ai-published-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-published-diagrams-api-openapi.yml
- filename: zindex-ai-system-api-openapi.yml
  format: yaml
  label: Zindex System API
  slug: zindex-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zindex-ai/openapi/zindex-ai-system-api-openapi.yml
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
  domain: zindex.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 01:10:13 2027 GMT
  host: zindex.ai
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
- cert_expires: Mar  8 02:41:36 2027 GMT
  host: api.zindex.ai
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
name: Zindex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zindex, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zindex
provider_slug: zindex-ai
slug: zindex-ai-domain-security
source_filename: zindex-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zindex.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:10:13 2027 GMT\n  hsts: false\n- host: api.zindex.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 02:41:36 2027 GMT\n  hsts: false\ndomains:\n- domain: zindex.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zindex-ai/security/zindex-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Diagramming
- Immutable
- Platform
- Storage
---
