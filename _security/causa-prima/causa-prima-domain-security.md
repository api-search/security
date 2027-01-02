---
api_specs:
- filename: causa-prima-invoices-api-openapi.yml
  format: yaml
  label: Causa Prima Invoices API
  slug: causa-prima-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-invoices-api-openapi.yml
- filename: causa-prima-jurisdictions-api-openapi.yml
  format: yaml
  label: Causa Prima Jurisdictions API
  slug: causa-prima-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-jurisdictions-api-openapi.yml
- filename: causa-prima-scribo-api-openapi.yml
  format: yaml
  label: Causa Prima Scribo API
  slug: causa-prima-scribo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-scribo-api-openapi.yml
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
  domain: causaprima.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 19:37:46 2027 GMT
  host: causaprima.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 13:34:29 2027 GMT
  host: scribo.causaprima.ai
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
name: Causa Prima Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Causa Prima, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Causa Prima
provider_slug: causa-prima
slug: causa-prima-domain-security
source_filename: causa-prima-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: causaprima.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:37:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: scribo.causaprima.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:34:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: causaprima.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/causa-prima/security/causa-prima-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Fintech
- E-Invoicing
- Invoicing
- Payments
- Compliance
- Germany
- EN 16931
- Agents
- MCP
---
