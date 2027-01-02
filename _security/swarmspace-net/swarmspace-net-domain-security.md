---
api_specs:
- filename: swarmspace-net-api-openapi.json
  format: json
  label: Swarmspace API API
  slug: swarmspace-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmspace-net/openapi/_original/swarmspace-net-api-openapi.json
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
  domain: swarmspace.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 11:19:06 2027 GMT
  host: www.swarmspace.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 02:14:31 2027 GMT
  host: swarmspace.net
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
name: Swarmspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarmspace, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Swarmspace
provider_slug: swarmspace-net
slug: swarmspace-net-domain-security
source_filename: swarmspace-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swarmspace.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:19:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: swarmspace.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:14:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: swarmspace.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarmspace-net/security/swarmspace-net-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Troubleshooting
- File Storage
- Agent Identity
- MCP
- Search
---
