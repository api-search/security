---
api_specs:
- filename: burrow-events-api-openapi.yml
  format: yaml
  label: Burrow Events API
  slug: burrow-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/burrow/openapi/burrow-events-api-openapi.yml
- filename: burrow-mcp-api-openapi.yml
  format: yaml
  label: Burrow MCP API
  slug: burrow-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/burrow/openapi/burrow-mcp-api-openapi.yml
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
  domain: useburrow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:16:31 2027 GMT
  host: useburrow.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.useburrow.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Burrow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Burrow, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Burrow
provider_slug: burrow
slug: burrow-domain-security
source_filename: burrow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useburrow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:16:31 2027 GMT\n  hsts: false\n- host: api.useburrow.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: useburrow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/burrow/security/burrow-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Software-as-a-Service
- Reporting
- Automation
---
