---
api_specs:
- filename: slidphilabs-com-auth-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Auth API
  slug: slidphilabs-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-auth-api-openapi.yml
- filename: slidphilabs-com-commerce-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Commerce API
  slug: slidphilabs-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-commerce-api-openapi.yml
- filename: slidphilabs-com-compression-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Compression API
  slug: slidphilabs-com-compression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-compression-api-openapi.yml
- filename: slidphilabs-com-discovery-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Discovery API
  slug: slidphilabs-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-discovery-api-openapi.yml
- filename: slidphilabs-com-home-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Home API
  slug: slidphilabs-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-home-api-openapi.yml
- filename: slidphilabs-com-mcp-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. MCP API
  slug: slidphilabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-mcp-api-openapi.yml
- filename: slidphilabs-com-olympiad-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Olympiad API
  slug: slidphilabs-com-olympiad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-olympiad-api-openapi.yml
- filename: slidphilabs-com-toys-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Toys API
  slug: slidphilabs-com-toys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-toys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slidphilabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 07:57:14 2027 GMT
  host: slidphilabs.com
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
- cert_expires: Feb 27 07:57:14 2027 GMT
  host: www.slidphilabs.com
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
name: Slid Phi Labs, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slid Phi Labs, Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Slid Phi Labs, Inc.
provider_slug: slidphilabs-com
slug: slidphilabs-com-domain-security
source_filename: slidphilabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slidphilabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.slidphilabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:57:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: slidphilabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slidphilabs-com/security/slidphilabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Security
- Transparency
- Open Source
- Developer Tools
---
