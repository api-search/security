---
api_specs:
- filename: odooconsole-com-discovery-api-openapi.yml
  format: yaml
  label: OConsole Discovery API
  slug: odooconsole-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odooconsole-com/openapi/odooconsole-com-discovery-api-openapi.yml
- filename: odooconsole-com-mcp-api-openapi.yml
  format: yaml
  label: OConsole MCP API
  slug: odooconsole-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odooconsole-com/openapi/odooconsole-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: odooconsole.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 15:05:37 2027 GMT
  host: www.odooconsole.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 07:55:37 2027 GMT
  host: mcp.odooconsole.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OConsole Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OConsole, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OConsole
provider_slug: odooconsole-com
slug: odooconsole-com-domain-security
source_filename: odooconsole-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.odooconsole.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:05:37 2027 GMT\n  hsts: null\n- host: mcp.odooconsole.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 07:55:37 2027 GMT\n  hsts: null\ndomains:\n- domain: odooconsole.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odooconsole-com/security/odooconsole-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- ERP
- Hosting
- Odoo
---
