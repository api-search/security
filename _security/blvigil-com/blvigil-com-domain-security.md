---
api_specs:
- filename: blvigil-com-agent-api-openapi.yml
  format: yaml
  label: Vigil Agent API
  slug: blvigil-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvigil-com/openapi/blvigil-com-agent-api-openapi.yml
- filename: blvigil-com-mcp-api-openapi.yml
  format: yaml
  label: Vigil MCP API
  slug: blvigil-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blvigil-com/openapi/blvigil-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: blvigil.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: blvigil.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 27 18:15:16 2027 GMT
  host: blvigil.com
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
name: Vigil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vigil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vigil
provider_slug: blvigil-com
slug: blvigil-com-domain-security
source_filename: blvigil-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blvigil.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:15:16 2027 GMT\n  hsts: false\ndomains:\n- domain: blvigil.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: blvigil.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/blvigil-com/security/blvigil-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Home Automation
- Security
- Smart Home
- Software
- Mac
- Windows
---
