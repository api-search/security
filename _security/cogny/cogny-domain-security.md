---
api_specs:
- filename: cogny-reports-api-openapi.yml
  format: yaml
  label: Cogny Reports API
  slug: cogny-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogny/openapi/cogny-reports-api-openapi.yml
- filename: cogny-tickets-api-openapi.yml
  format: yaml
  label: Cogny Tickets API
  slug: cogny-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogny/openapi/cogny-tickets-api-openapi.yml
- filename: cogny-warehouses-api-openapi.yml
  format: yaml
  label: Cogny Warehouses API
  slug: cogny-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogny/openapi/cogny-warehouses-api-openapi.yml
- filename: cogny-webhooks-api-openapi.yml
  format: yaml
  label: Cogny Webhooks API
  slug: cogny-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogny/openapi/cogny-webhooks-api-openapi.yml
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
  domain: cogny.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 25 07:20:15 2027 GMT
  host: www.cogny.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 07:33:15 2027 GMT
  host: cogny.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.cogny.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cogny Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cogny, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cogny
provider_slug: cogny
slug: cogny-domain-security
source_filename: cogny-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cogny.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 07:20:15 2027 GMT\n  hsts: false\n- host: cogny.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 07:33:15 2027 GMT\n  hsts: false\n- host: api.cogny.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cogny.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cogny/security/cogny-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Ai Enterprise Software
- Marketing
- Marketing Analytics
- Marketing Automation
- MCP
- Agents
- Data Warehouse
- Advertising
---
