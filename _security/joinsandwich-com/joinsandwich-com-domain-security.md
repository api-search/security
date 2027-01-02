---
api_specs:
- filename: joinsandwich-com-auth-api-openapi.yml
  format: yaml
  label: joinsandwich-com Auth API
  slug: joinsandwich-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-auth-api-openapi.yml
- filename: joinsandwich-com-community-api-openapi.yml
  format: yaml
  label: joinsandwich-com Community API
  slug: joinsandwich-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-community-api-openapi.yml
- filename: joinsandwich-com-content-api-openapi.yml
  format: yaml
  label: joinsandwich-com Content API
  slug: joinsandwich-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-content-api-openapi.yml
- filename: joinsandwich-com-discovery-api-openapi.yml
  format: yaml
  label: joinsandwich-com Discovery API
  slug: joinsandwich-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-discovery-api-openapi.yml
- filename: joinsandwich-com-mcp-api-openapi.yml
  format: yaml
  label: joinsandwich-com MCP API
  slug: joinsandwich-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-mcp-api-openapi.yml
- filename: joinsandwich-com-newsletter-api-openapi.yml
  format: yaml
  label: joinsandwich-com Newsletter API
  slug: joinsandwich-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joinsandwich-com/openapi/joinsandwich-com-newsletter-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: joinsandwich.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 10:00:06 2027 GMT
  host: joinsandwich.com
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
- cert_expires: Jan 18 16:35:05 2027 GMT
  host: dev.joinsandwich.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 10:00:06 2027 GMT
  host: www.joinsandwich.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: joinsandwich-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for joinsandwich-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: joinsandwich-com
provider_slug: joinsandwich-com
slug: joinsandwich-com-domain-security
source_filename: joinsandwich-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinsandwich.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:00:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.joinsandwich.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 16:35:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.joinsandwich.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:00:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: joinsandwich.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joinsandwich-com/security/joinsandwich-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Directory
- Caregiving
- Technology
---
