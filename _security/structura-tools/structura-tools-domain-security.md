---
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
  domain: structura.tools
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 10:18:32 2027 GMT
  host: structura.tools
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 09:26:46 2027 GMT
  host: mcp.structura.tools
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Structura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Structura, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Structura
provider_slug: structura-tools
slug: structura-tools-domain-security
source_filename: structura-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: structura.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:18:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.structura.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:26:46 2027 GMT\n  hsts: false\ndomains:\n- domain: structura.tools\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/structura-tools/security/structura-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Code Generation
- Domain Modeling
- UML
- Software Architecture
- Low-Code
- Compliance
- MCP
---
