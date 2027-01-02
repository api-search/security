---
api_specs:
- filename: missinglinkz-io-openapi-generated.yml
  format: yaml
  label: MissingLinkz REST API
  slug: missinglinkz-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missinglinkz-io/openapi/_ae-authored/missinglinkz-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: missinglinkz.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 17:04:43 2027 GMT
  host: missinglinkz.io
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
name: MissingLinkz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MissingLinkz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MissingLinkz
provider_slug: missinglinkz-io
slug: missinglinkz-io-domain-security
source_filename: missinglinkz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: missinglinkz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:04:43 2027 GMT\n  hsts: false\ndomains:\n- domain: missinglinkz.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/missinglinkz-io/security/missinglinkz-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Marketing
- UTM
- Link Validation
- Campaigns
- Open Graph
- MCP
- CLI
- AI Agents
---
