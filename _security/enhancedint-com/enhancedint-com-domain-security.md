---
api_specs:
- filename: enhancedint-com-agent-api-openapi.yml
  format: yaml
  label: enhancedint-com Agent API
  slug: enhancedint-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enhancedint-com/openapi/enhancedint-com-agent-api-openapi.yml
- filename: enhancedint-com-mcp-api-openapi.yml
  format: yaml
  label: enhancedint-com MCP API
  slug: enhancedint-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enhancedint-com/openapi/enhancedint-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: enhancedint.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 22:51:44 2027 GMT
  host: www.enhancedint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 22:51:44 2027 GMT
  host: book.enhancedint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: enhancedint-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for enhancedint-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: enhancedint-com
provider_slug: enhancedint-com
slug: enhancedint-com-domain-security
source_filename: enhancedint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enhancedint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:51:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: book.enhancedint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:51:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: enhancedint.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enhancedint-com/security/enhancedint-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Websites
- Receptionist
- Booking
- Local Business
- Automation
---
