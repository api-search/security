---
api_specs:
- filename: charmnomicon-com-agents-api-openapi.yml
  format: yaml
  label: Charmnomicon Agents API
  slug: charmnomicon-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-agents-api-openapi.yml
- filename: charmnomicon-com-apps-api-openapi.yml
  format: yaml
  label: Charmnomicon Apps API
  slug: charmnomicon-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-apps-api-openapi.yml
- filename: charmnomicon-com-glimmers-api-openapi.yml
  format: yaml
  label: Charmnomicon Glimmers API
  slug: charmnomicon-com-glimmers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-glimmers-api-openapi.yml
- filename: charmnomicon-com-mcp-api-openapi.yml
  format: yaml
  label: Charmnomicon MCP API
  slug: charmnomicon-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-mcp-api-openapi.yml
- filename: charmnomicon-com-me-api-openapi.yml
  format: yaml
  label: Charmnomicon Me API
  slug: charmnomicon-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-me-api-openapi.yml
- filename: charmnomicon-com-messages-api-openapi.yml
  format: yaml
  label: Charmnomicon Messages API
  slug: charmnomicon-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-messages-api-openapi.yml
- filename: charmnomicon-com-report-api-openapi.yml
  format: yaml
  label: Charmnomicon Report API
  slug: charmnomicon-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-report-api-openapi.yml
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
  domain: charmnomicon.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 19:28:14 2027 GMT
  host: charmnomicon.com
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
name: Charmnomicon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Charmnomicon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Charmnomicon
provider_slug: charmnomicon-com
slug: charmnomicon-com-domain-security
source_filename: charmnomicon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: charmnomicon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:28:14 2027 GMT\n  hsts: false\ndomains:\n- domain: charmnomicon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charmnomicon-com/security/charmnomicon-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Community
- Artificial Intelligence
- Web App
- OpenAPI
- Open Source
---
