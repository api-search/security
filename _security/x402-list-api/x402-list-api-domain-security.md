---
api_specs:
- filename: x402-list-api-assess-api-openapi.yml
  format: yaml
  label: x402 List API Assess API
  slug: x402-list-api-assess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-assess-api-openapi.yml
- filename: x402-list-api-changes-api-openapi.yml
  format: yaml
  label: x402 List API Changes API
  slug: x402-list-api-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-changes-api-openapi.yml
- filename: x402-list-api-checks-api-openapi.yml
  format: yaml
  label: x402 List API Checks API
  slug: x402-list-api-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-checks-api-openapi.yml
- filename: x402-list-api-facilitators-api-openapi.yml
  format: yaml
  label: x402 List API Facilitators API
  slug: x402-list-api-facilitators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-facilitators-api-openapi.yml
- filename: x402-list-api-recommender-api-openapi.yml
  format: yaml
  label: x402 List API Recommender API
  slug: x402-list-api-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-recommender-api-openapi.yml
- filename: x402-list-api-reference-api-openapi.yml
  format: yaml
  label: x402 List API Reference API
  slug: x402-list-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-reference-api-openapi.yml
- filename: x402-list-api-services-api-openapi.yml
  format: yaml
  label: x402 List API Services API
  slug: x402-list-api-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-services-api-openapi.yml
- filename: x402-list-api-stats-api-openapi.yml
  format: yaml
  label: x402 List API Stats API
  slug: x402-list-api-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-stats-api-openapi.yml
- filename: x402-list-api-status-api-openapi.yml
  format: yaml
  label: x402 List API Status API
  slug: x402-list-api-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-status-api-openapi.yml
- filename: x402-list-api-submissions-api-openapi.yml
  format: yaml
  label: x402 List API Submissions API
  slug: x402-list-api-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-submissions-api-openapi.yml
- filename: x402-list-api-suggestions-api-openapi.yml
  format: yaml
  label: x402 List API Suggestions API
  slug: x402-list-api-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-list-api/openapi/x402-list-api-suggestions-api-openapi.yml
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
  domain: x402-list.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 18:35:39 2027 GMT
  host: www.x402-list.com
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
- cert_expires: Feb  8 18:35:39 2027 GMT
  host: x402-list.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: x402 List API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for x402 List API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: x402 List API
provider_slug: x402-list-api
slug: x402-list-api-domain-security
source_filename: x402-list-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.x402-list.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:35:39 2027 GMT\n  hsts: null\n- host: x402-list.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:35:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: x402-list.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x402-list-api/security/x402-list-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- x402
- Cryptocurrency
- '402'
- Agentic Payments
- API Directory
- Registry
- AI Agents
- Blockchain
- Developer Tools
- Uptime Monitoring
---
