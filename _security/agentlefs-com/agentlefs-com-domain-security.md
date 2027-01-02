---
api_specs:
- filename: agentlefs-com-openapi-generated.yml
  format: yaml
  label: agentleFS API
  slug: agentlefs-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentlefs-com/openapi/_ae-authored/agentlefs-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentlefs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 17 12:50:22 2027 GMT
  host: agentlefs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 12:50:25 2027 GMT
  host: mcp.agentlefs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: agentleFS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agentleFS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: agentleFS
provider_slug: agentlefs-com
slug: agentlefs-com-domain-security
source_filename: agentlefs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentlefs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 12:50:22 2027 GMT\n  hsts: false\n- host: mcp.agentlefs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 12:50:25 2027 GMT\n  hsts: null\ndomains:\n- domain: agentlefs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentlefs-com/security/agentlefs-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Collaboration
- Artificial Intelligence
- Workspace
- Team
- Permissioned
- Company
---
