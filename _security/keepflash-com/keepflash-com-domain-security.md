---
api_specs:
- filename: keepflash-com-agent-authorization-api-openapi.yml
  format: yaml
  label: KeepFlash Agent authorization API
  slug: keepflash-com-agent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keepflash-com/openapi/keepflash-com-agent-authorization-api-openapi.yml
- filename: keepflash-com-mcp-api-openapi.yml
  format: yaml
  label: KeepFlash MCP API
  slug: keepflash-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keepflash-com/openapi/keepflash-com-mcp-api-openapi.yml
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
  domain: keepflash.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 14:04:07 2027 GMT
  host: keepflash.com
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
name: KeepFlash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeepFlash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: KeepFlash
provider_slug: keepflash-com
slug: keepflash-com-domain-security
source_filename: keepflash-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keepflash.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:04:07 2027 GMT\n  hsts: false\ndomains:\n- domain: keepflash.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keepflash-com/security/keepflash-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Knowledge Management
- Personal Knowledge Library
- Productivity
- Search
---
