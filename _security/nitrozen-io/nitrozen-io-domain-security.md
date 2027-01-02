---
api_specs:
- filename: nitrozen-io-authentication-api-openapi.yml
  format: yaml
  label: Nitrozen Authentication API
  slug: nitrozen-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-authentication-api-openapi.yml
- filename: nitrozen-io-entries-api-openapi.yml
  format: yaml
  label: Nitrozen Entries API
  slug: nitrozen-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-entries-api-openapi.yml
- filename: nitrozen-io-projects-api-openapi.yml
  format: yaml
  label: Nitrozen Projects API
  slug: nitrozen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-projects-api-openapi.yml
- filename: nitrozen-io-public-api-openapi.yml
  format: yaml
  label: Nitrozen Public API
  slug: nitrozen-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-public-api-openapi.yml
- filename: nitrozen-io-users-api-openapi.yml
  format: yaml
  label: Nitrozen Users API
  slug: nitrozen-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitrozen-io/openapi/nitrozen-io-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-25'
    index:
    - alpn:
      - h2
      target: nitrozen.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: nitrozen.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 10:04:28 2027 GMT
  host: nitrozen.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nitrozen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nitrozen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Nitrozen
provider_slug: nitrozen-io
slug: nitrozen-io-domain-security
source_filename: nitrozen-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nitrozen.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:04:28 2027 GMT\n  hsts: false\ndomains:\n- domain: nitrozen.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: true\n    index:\n    - target: nitrozen.io\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/nitrozen-io/security/nitrozen-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Widgets
---
