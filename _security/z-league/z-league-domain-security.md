---
api_specs:
- filename: z-league-leads-api-openapi.yml
  format: yaml
  label: Z League Leads API
  slug: z-league-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/z-league/openapi/z-league-leads-api-openapi.yml
- filename: z-league-webhooks-api-openapi.yml
  format: yaml
  label: Z League Webhooks API
  slug: z-league-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/z-league/openapi/z-league-webhooks-api-openapi.yml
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
  domain: gomega.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
hosts:
- cert_expires: Jan 31 20:05:14 2027 GMT
  host: www.gomega.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 16:45:45 2027 GMT
  host: docs.gomega.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 16:28:57 2027 GMT
  host: app.gomega.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Z League Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Z League, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Z League
provider_slug: z-league
slug: z-league-domain-security
source_filename: z-league-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gomega.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:05:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.gomega.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 16:45:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.gomega.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:28:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gomega.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/z-league/security/z-league-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Leads
- Marketing
- AI Agents
- SEO
- Advertising
- Webhook
- Gaming
---
