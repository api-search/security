---
api_specs:
- filename: centipidbilling-async-api-openapi.yml
  format: yaml
  label: Centipid Technologies Async API
  slug: centipidbilling-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centipidbilling/openapi/centipidbilling-async-api-openapi.yml
- filename: centipidbilling-collections-api-openapi.yml
  format: yaml
  label: Centipid Technologies Collections API
  slug: centipidbilling-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centipidbilling/openapi/centipidbilling-collections-api-openapi.yml
- filename: centipidbilling-interface-api-openapi.yml
  format: yaml
  label: Centipid Technologies Interface API
  slug: centipidbilling-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centipidbilling/openapi/centipidbilling-interface-api-openapi.yml
- filename: centipidbilling-mcp-api-openapi.yml
  format: yaml
  label: Centipid Technologies MCP API
  slug: centipidbilling-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centipidbilling/openapi/centipidbilling-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: centipidbilling.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:44:45 2027 GMT
  host: centipidbilling.com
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
- cert_expires: Feb 11 12:44:45 2027 GMT
  host: docs.centipidbilling.com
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
- cert_expires: Jan 29 13:48:20 2027 GMT
  host: mcp.centipidbilling.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Centipid Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Centipid Technologies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Centipid Technologies
provider_slug: centipidbilling
slug: centipidbilling-domain-security
source_filename: centipidbilling-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: centipidbilling.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.centipidbilling.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.centipidbilling.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: centipidbilling.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/centipidbilling/security/centipidbilling-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- ISP
- Billing
- OSS BSS
- Telecommunications
---
