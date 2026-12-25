---
api_specs:
- filename: fluf-io-openapi.yml
  format: yaml
  label: FLUF Developer API
  slug: fluf-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluf-io/openapi/fluf-io-openapi.yml
- filename: fluf-io-agentic-openapi.yml
  format: yaml
  label: FLUF Agentic Commerce API
  slug: fluf-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluf-io/openapi/fluf-io-agentic-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fluf.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  1 12:51:10 2027 GMT
  host: fluf.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FLUF Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FLUF Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FLUF Connect
provider_slug: fluf-io
slug: fluf-io-domain-security
source_filename: fluf-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 12:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fluf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluf-io/security/fluf-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ecommerce
- Marketplaces
- Crosslisting
- Inventory Management
- Resale
- Webhooks
- MCP
---
