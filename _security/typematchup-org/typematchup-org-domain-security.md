---
api_specs:
- filename: typematchup-org-directory-api-openapi.yml
  format: yaml
  label: TypeMatchup Directory API
  slug: typematchup-org-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typematchup-org/openapi/typematchup-org-directory-api-openapi.yml
- filename: typematchup-org-mcp-api-openapi.yml
  format: yaml
  label: TypeMatchup MCP API
  slug: typematchup-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typematchup-org/openapi/typematchup-org-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: typematchup.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 04:16:25 2027 GMT
  host: www.typematchup.org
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
name: TypeMatchup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TypeMatchup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: TypeMatchup
provider_slug: typematchup-org
slug: typematchup-org-domain-security
source_filename: typematchup-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.typematchup.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:16:25 2027 GMT\n  hsts: false\ndomains:\n- domain: typematchup.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/typematchup-org/security/typematchup-org-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Pokemon
- Type Calculator
- Battle Simulator
- Team Builder
- AI Assistant
---
