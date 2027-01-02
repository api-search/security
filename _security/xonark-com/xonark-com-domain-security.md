---
api_specs:
- filename: xonark-com-auth-md-api-openapi.yml
  format: yaml
  label: Xonark Auth.md API
  slug: xonark-com-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonark-com/openapi/xonark-com-auth-md-api-openapi.yml
- filename: xonark-com-mcp-api-openapi.yml
  format: yaml
  label: Xonark MCP API
  slug: xonark-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonark-com/openapi/xonark-com-mcp-api-openapi.yml
- filename: xonark-com-public-api-openapi.yml
  format: yaml
  label: Xonark Public API
  slug: xonark-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonark-com/openapi/xonark-com-public-api-openapi.yml
- filename: xonark-com-well-known-api-openapi.yml
  format: yaml
  label: Xonark .well Known API
  slug: xonark-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonark-com/openapi/xonark-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      - h2
      target: xonark.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: xonark.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Feb 25 04:30:10 2027 GMT
  host: xonark.com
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
- cert_expires: Jan 23 17:17:19 2027 GMT
  host: book.xonark.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Xonark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xonark, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Xonark
provider_slug: xonark-com
slug: xonark-com-domain-security
source_filename: xonark-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xonark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:30:10 2027 GMT\n  hsts: false\n- host: book.xonark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:17:19 2027 GMT\n  hsts: false\ndomains:\n- domain: xonark.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: xonark.com\n      alpn:\n      - mcp\n      - h2\n\
  \    agents: []\n"
source_yaml_url: https://artifacts.apis.io/xonark-com/security/xonark-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Dental clinics
- Leakage Prevention
- Appointment Scheduling
- Practice integration
---
