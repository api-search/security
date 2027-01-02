---
api_specs:
- filename: kaiv-ai-account-api-openapi.yml
  format: yaml
  label: kaiv-ai Account API
  slug: kaiv-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-account-api-openapi.yml
- filename: kaiv-ai-activity-api-openapi.yml
  format: yaml
  label: kaiv-ai Activity API
  slug: kaiv-ai-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-activity-api-openapi.yml
- filename: kaiv-ai-changes-api-openapi.yml
  format: yaml
  label: kaiv-ai Changes API
  slug: kaiv-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-changes-api-openapi.yml
- filename: kaiv-ai-credentials-api-openapi.yml
  format: yaml
  label: kaiv-ai Credentials API
  slug: kaiv-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-credentials-api-openapi.yml
- filename: kaiv-ai-documents-api-openapi.yml
  format: yaml
  label: kaiv-ai Documents API
  slug: kaiv-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-documents-api-openapi.yml
- filename: kaiv-ai-keys-api-openapi.yml
  format: yaml
  label: kaiv-ai Keys API
  slug: kaiv-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-keys-api-openapi.yml
- filename: kaiv-ai-no-account-api-openapi.yml
  format: yaml
  label: kaiv-ai No account API
  slug: kaiv-ai-no-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-no-account-api-openapi.yml
- filename: kaiv-ai-policies-api-openapi.yml
  format: yaml
  label: kaiv-ai Policies API
  slug: kaiv-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-policies-api-openapi.yml
- filename: kaiv-ai-servers-api-openapi.yml
  format: yaml
  label: kaiv-ai Servers API
  slug: kaiv-ai-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-servers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kaiv.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  5 15:24:38 2027 GMT
  host: kaiv.ai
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
- cert_expires: Feb  5 05:34:22 2027 GMT
  host: api.kaiv.ai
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
name: kaiv-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kaiv-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: kaiv-ai
provider_slug: kaiv-ai
slug: kaiv-ai-domain-security
source_filename: kaiv-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaiv.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kaiv.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 05:34:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kaiv.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaiv-ai/security/kaiv-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- MCP
- Bridge
- Enterprise
- Developer Tools
---
