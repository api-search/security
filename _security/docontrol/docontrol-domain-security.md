---
api_specs:
- filename: docontrol-authentication-api-openapi.yml
  format: yaml
  label: DoControl Authentication API
  slug: docontrol-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docontrol/openapi/docontrol-authentication-api-openapi.yml
- filename: docontrol-graph-ql-api-openapi.yml
  format: yaml
  label: DoControl Graph QL API
  slug: docontrol-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docontrol/openapi/docontrol-graph-ql-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docontrol.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 26 10:05:09 2027 GMT
  host: www.docontrol.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 25 23:59:59 2027 GMT
  host: apollo-gateway-v4-api.prod.docontrol.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 10:45:51 2027 GMT
  host: docs.docontrol.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DoControl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DoControl, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DoControl
provider_slug: docontrol
slug: docontrol-domain-security
source_filename: docontrol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docontrol.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 10:05:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apollo-gateway-v4-api.prod.docontrol.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 25 23:59:59 2027 GMT\n  hsts: null\n- host: docs.docontrol.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 10:45:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docontrol.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docontrol/security/docontrol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Security
- SaaS Security
- Data Access Governance
- Data Loss Prevention
- Insider Risk Management
- SSPM
- GraphQL
- MCP
---
