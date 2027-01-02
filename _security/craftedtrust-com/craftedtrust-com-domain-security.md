---
api_specs:
- filename: craftedtrust-com-mcp-api-openapi.yml
  format: yaml
  label: CraftedTrust MCP API
  slug: craftedtrust-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-mcp-api-openapi.yml
- filename: craftedtrust-com-public-api-openapi.yml
  format: yaml
  label: CraftedTrust Public API
  slug: craftedtrust-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-public-api-openapi.yml
- filename: craftedtrust-com-publisher-api-openapi.yml
  format: yaml
  label: CraftedTrust Publisher API
  slug: craftedtrust-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-publisher-api-openapi.yml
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
  domain: craftedtrust.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 05:59:43 2027 GMT
  host: craftedtrust.com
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
- cert_expires: Jan 31 22:50:26 2027 GMT
  host: mcp.craftedtrust.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CraftedTrust Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CraftedTrust, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CraftedTrust
provider_slug: craftedtrust-com
slug: craftedtrust-com-domain-security
source_filename: craftedtrust-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craftedtrust.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 05:59:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.craftedtrust.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:50:26 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: craftedtrust.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craftedtrust-com/security/craftedtrust-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- MCP
- AI Agents
- Security
- Trust Registry
- Security Scanning
---
