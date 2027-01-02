---
api_specs:
- filename: mzizi-dev-architecture-api-openapi.yml
  format: yaml
  label: Mzizi Architecture API
  slug: mzizi-dev-architecture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-architecture-api-openapi.yml
- filename: mzizi-dev-brand-api-openapi.yml
  format: yaml
  label: Mzizi Brand API
  slug: mzizi-dev-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-brand-api-openapi.yml
- filename: mzizi-dev-content-api-openapi.yml
  format: yaml
  label: Mzizi Content API
  slug: mzizi-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-content-api-openapi.yml
- filename: mzizi-dev-discovery-api-openapi.yml
  format: yaml
  label: Mzizi Discovery API
  slug: mzizi-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-discovery-api-openapi.yml
- filename: mzizi-dev-mcp-api-openapi.yml
  format: yaml
  label: Mzizi MCP API
  slug: mzizi-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-mcp-api-openapi.yml
- filename: mzizi-dev-registry-api-openapi.yml
  format: yaml
  label: Mzizi Registry API
  slug: mzizi-dev-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-registry-api-openapi.yml
- filename: mzizi-dev-ubuntu-api-openapi.yml
  format: yaml
  label: Mzizi Ubuntu API
  slug: mzizi-dev-ubuntu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-ubuntu-api-openapi.yml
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
  domain: mzizi.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 04:03:30 2027 GMT
  host: mzizi.dev
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 25 09:17:26 2027 GMT
  host: api.mzizi.dev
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mzizi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mzizi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Mzizi
provider_slug: mzizi-dev
slug: mzizi-dev-domain-security
source_filename: mzizi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mzizi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:03:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.mzizi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:17:26 2027 GMT\n  hsts: null\ndomains:\n- domain: mzizi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mzizi-dev/security/mzizi-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Programming Language
- Open Source
- Rust
- Compilers
- UI Components
---
