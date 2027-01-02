---
api_specs:
- filename: xavio-in-bookings-api-openapi.yml
  format: yaml
  label: xavio-in Bookings API
  slug: xavio-in-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-bookings-api-openapi.yml
- filename: xavio-in-discovery-api-openapi.yml
  format: yaml
  label: xavio-in Discovery API
  slug: xavio-in-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-discovery-api-openapi.yml
- filename: xavio-in-leads-api-openapi.yml
  format: yaml
  label: xavio-in Leads API
  slug: xavio-in-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-leads-api-openapi.yml
- filename: xavio-in-mcp-api-openapi.yml
  format: yaml
  label: xavio-in MCP API
  slug: xavio-in-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-mcp-api-openapi.yml
- filename: xavio-in-orders-api-openapi.yml
  format: yaml
  label: xavio-in Orders API
  slug: xavio-in-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-orders-api-openapi.yml
- filename: xavio-in-products-api-openapi.yml
  format: yaml
  label: xavio-in Products API
  slug: xavio-in-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-products-api-openapi.yml
- filename: xavio-in-stories-api-openapi.yml
  format: yaml
  label: xavio-in Stories API
  slug: xavio-in-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-stories-api-openapi.yml
- filename: xavio-in-uploads-api-openapi.yml
  format: yaml
  label: xavio-in Uploads API
  slug: xavio-in-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-uploads-api-openapi.yml
- filename: xavio-in-webhooks-api-openapi.yml
  format: yaml
  label: xavio-in Webhooks API
  slug: xavio-in-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: xavio.in
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: nafafy.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: nafafy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: xavio.in
  https: false
  https_record:
    present: false
- cert_expires: Jan 23 09:51:31 2027 GMT
  host: nafafy.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: xavio-in Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xavio-in, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: xavio-in
provider_slug: xavio-in
slug: xavio-in-domain-security
source_filename: xavio-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xavio.in\n  https_record:\n    present: false\n  https: false\n- host: nafafy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:51:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xavio.in\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nafafy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: nafafy.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/xavio-in/security/xavio-in-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Placeholder
---
