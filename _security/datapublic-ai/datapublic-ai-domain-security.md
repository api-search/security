---
api_specs:
- filename: datapublic-ai-openapi.yml
  format: yaml
  label: DataPublic API
  slug: datapublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datapublic-ai/openapi/datapublic-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: datapublic.ai
  spf: true
hosts:
- cert_expires: Feb 15 13:59:14 2027 GMT
  host: datapublic.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DataPublic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataPublic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataPublic
provider_slug: datapublic-ai
slug: datapublic-ai-domain-security
source_filename: datapublic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datapublic.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:59:14 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: datapublic.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datapublic-ai/security/datapublic-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company Data
- France
- Open Data
- Business Registry
- Legal
- Public Procurement
- MCP
- Financial Statements
---
