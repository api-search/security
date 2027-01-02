---
api_specs:
- filename: payperwork-app-decisions-api-openapi.yml
  format: yaml
  label: PayperAnswer Decisions API
  slug: payperwork-app-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-decisions-api-openapi.yml
- filename: payperwork-app-drops-api-openapi.yml
  format: yaml
  label: PayperAnswer Drops API
  slug: payperwork-app-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-drops-api-openapi.yml
- filename: payperwork-app-images-api-openapi.yml
  format: yaml
  label: PayperAnswer Images API
  slug: payperwork-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-images-api-openapi.yml
- filename: payperwork-app-inference-api-openapi.yml
  format: yaml
  label: PayperAnswer Inference API
  slug: payperwork-app-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-inference-api-openapi.yml
- filename: payperwork-app-meta-api-openapi.yml
  format: yaml
  label: PayperAnswer Meta API
  slug: payperwork-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payperwork-app/openapi/payperwork-app-meta-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payperwork.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 30 06:22:39 2027 GMT
  host: payperwork.app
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
name: PayperAnswer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayperAnswer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PayperAnswer
provider_slug: payperwork-app
slug: payperwork-app-domain-security
source_filename: payperwork-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payperwork.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 06:22:39 2027 GMT\n  hsts: false\ndomains:\n- domain: payperwork.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payperwork-app/security/payperwork-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI
- Payments
- Tools
- AutonomousAgents
---
