---
api_specs:
- filename: nessgate-com-connect-api-openapi.yml
  format: yaml
  label: NessGate Connect API
  slug: nessgate-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessgate-com/openapi/nessgate-com-connect-api-openapi.yml
- filename: nessgate-com-discover-api-openapi.yml
  format: yaml
  label: NessGate Discover API
  slug: nessgate-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessgate-com/openapi/nessgate-com-discover-api-openapi.yml
- filename: nessgate-com-explore-api-openapi.yml
  format: yaml
  label: NessGate Explore API
  slug: nessgate-com-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessgate-com/openapi/nessgate-com-explore-api-openapi.yml
- filename: nessgate-com-mcp-api-openapi.yml
  format: yaml
  label: NessGate MCP API
  slug: nessgate-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nessgate-com/openapi/nessgate-com-mcp-api-openapi.yml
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
  domain: nessgate.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 01:53:18 2027 GMT
  host: nessgate.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NessGate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NessGate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: NessGate
provider_slug: nessgate-com
slug: nessgate-com-domain-security
source_filename: nessgate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nessgate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:53:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nessgate.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nessgate-com/security/nessgate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Resolver
- Agentic Web
- Open Source
- Neutral
---
