---
api_specs:
- filename: systemlineage-com-deadlines-api-openapi.yml
  format: yaml
  label: SystemLineage Deadlines API
  slug: systemlineage-com-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemlineage-com/openapi/systemlineage-com-deadlines-api-openapi.yml
- filename: systemlineage-com-mcp-api-openapi.yml
  format: yaml
  label: SystemLineage MCP API
  slug: systemlineage-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/systemlineage-com/openapi/systemlineage-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: systemlineage.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 10:20:30 2027 GMT
  host: systemlineage.com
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
name: SystemLineage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SystemLineage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SystemLineage
provider_slug: systemlineage-com
slug: systemlineage-com-domain-security
source_filename: systemlineage-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: systemlineage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:20:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: systemlineage.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/systemlineage-com/security/systemlineage-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Compliance
- Datasets
- Regulatory
- Open Data
---
