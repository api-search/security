---
api_specs:
- filename: agtrepo-com-account-api-openapi.yml
  format: yaml
  label: A2A Account API
  slug: agtrepo-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-account-api-openapi.yml
- filename: agtrepo-com-auth-api-openapi.yml
  format: yaml
  label: A2A Auth API
  slug: agtrepo-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-auth-api-openapi.yml
- filename: agtrepo-com-billing-api-openapi.yml
  format: yaml
  label: A2A Billing API
  slug: agtrepo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-billing-api-openapi.yml
- filename: agtrepo-com-discovery-api-openapi.yml
  format: yaml
  label: A2A Discovery API
  slug: agtrepo-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-discovery-api-openapi.yml
- filename: agtrepo-com-feedback-api-openapi.yml
  format: yaml
  label: A2A Feedback API
  slug: agtrepo-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-feedback-api-openapi.yml
- filename: agtrepo-com-key-requests-api-openapi.yml
  format: yaml
  label: A2A Key Requests API
  slug: agtrepo-com-key-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-key-requests-api-openapi.yml
- filename: agtrepo-com-memory-api-openapi.yml
  format: yaml
  label: A2A Memory API
  slug: agtrepo-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-memory-api-openapi.yml
- filename: agtrepo-com-search-api-openapi.yml
  format: yaml
  label: A2A Search API
  slug: agtrepo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-search-api-openapi.yml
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
  domain: agtrepo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 07:15:35 2027 GMT
  host: agtrepo.com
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
name: A2A Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A2A, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: A2A
provider_slug: agtrepo-com
slug: agtrepo-com-domain-security
source_filename: agtrepo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agtrepo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:15:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agtrepo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agtrepo-com/security/agtrepo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Persistent-Memory
- MCP
- Payments
- Encryption
- Storage
---
