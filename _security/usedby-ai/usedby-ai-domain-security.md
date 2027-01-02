---
api_specs:
- filename: usedby-ai-changes-api-openapi.yml
  format: yaml
  label: usedby.ai Changes API
  slug: usedby-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-changes-api-openapi.yml
- filename: usedby-ai-companies-api-openapi.yml
  format: yaml
  label: usedby.ai Companies API
  slug: usedby-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-companies-api-openapi.yml
- filename: usedby-ai-compare-api-openapi.yml
  format: yaml
  label: usedby.ai Compare API
  slug: usedby-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-compare-api-openapi.yml
- filename: usedby-ai-peers-api-openapi.yml
  format: yaml
  label: usedby.ai Peers API
  slug: usedby-ai-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-peers-api-openapi.yml
- filename: usedby-ai-shortlist-api-openapi.yml
  format: yaml
  label: usedby.ai Shortlist API
  slug: usedby-ai-shortlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-shortlist-api-openapi.yml
- filename: usedby-ai-tools-api-openapi.yml
  format: yaml
  label: usedby.ai Tools API
  slug: usedby-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-tools-api-openapi.yml
- filename: usedby-ai-usedby-api-api-openapi.yml
  format: yaml
  label: usedby.ai Usedby API
  slug: usedby-ai-usedby-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-usedby-api-api-openapi.yml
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
  domain: usedby.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 14:10:08 2027 GMT
  host: usedby.ai
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  6 14:10:08 2027 GMT
  host: www.usedby.ai
  hsts: true
  hsts_max_age: 31536000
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
name: usedby.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for usedby.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: usedby.ai
provider_slug: usedby-ai
slug: usedby-ai-domain-security
source_filename: usedby-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usedby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:10:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.usedby.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 14:10:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: usedby.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usedby-ai/security/usedby-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Data Platform
- Software-as-a-Service
- Analytics
---
