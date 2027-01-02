---
api_specs:
- filename: ai-no-te-io-end-users-api-openapi.yml
  format: yaml
  label: AINS Brain End users API
  slug: ai-no-te-io-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-end-users-api-openapi.yml
- filename: ai-no-te-io-memory-api-openapi.yml
  format: yaml
  label: AINS Brain Memory API
  slug: ai-no-te-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-memory-api-openapi.yml
- filename: ai-no-te-io-service-api-openapi.yml
  format: yaml
  label: AINS Brain Service API
  slug: ai-no-te-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-service-api-openapi.yml
- filename: ai-no-te-io-sharing-api-openapi.yml
  format: yaml
  label: AINS Brain Sharing API
  slug: ai-no-te-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-sharing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ai-no-te.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 05:34:58 2027 GMT
  host: ai-no-te.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AINS Brain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AINS Brain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AINS Brain
provider_slug: ai-no-te-io
slug: ai-no-te-io-domain-security
source_filename: ai-no-te-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ai-no-te.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ai-no-te.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ai-no-te-io/security/ai-no-te-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Memory
- MCP
- Long-Term Memory
- Privacy
- SDK
---
