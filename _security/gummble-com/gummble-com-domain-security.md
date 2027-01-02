---
api_specs:
- filename: gummble-com-api-openapi-generated.yml
  format: yaml
  label: Gummble API Reference API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gummble-com/openapi/_ae-authored/gummble-com-api-openapi-generated.yml
- filename: gummble-com-core-openapi-generated.yml
  format: yaml
  label: Gummble core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gummble-com/openapi/_ae-authored/gummble-com-core-openapi-generated.yml
- filename: gummble-com-mcp-openapi-generated.yml
  format: yaml
  label: Gummble MCP API
  slug: mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gummble-com/openapi/_ae-authored/gummble-com-mcp-openapi-generated.yml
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
  domain: gummble.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 11:27:49 2027 GMT
  host: gummble.com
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
- cert_expires: Mar  6 06:30:29 2027 GMT
  host: docs.gummble.com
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
- cert_expires: Mar  6 06:30:29 2027 GMT
  host: api.gummble.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gummble Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gummble, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gummble
provider_slug: gummble-com
slug: gummble-com-domain-security
source_filename: gummble-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gummble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:27:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gummble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:30:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.gummble.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:30:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gummble.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gummble-com/security/gummble-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- UI
- Design
- Screenshots
---
