---
api_specs:
- filename: snaplab-dev-account-api-openapi.yml
  format: yaml
  label: snaplab-dev Account API
  slug: snaplab-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-account-api-openapi.yml
- filename: snaplab-dev-billing-api-openapi.yml
  format: yaml
  label: snaplab-dev Billing API
  slug: snaplab-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-billing-api-openapi.yml
- filename: snaplab-dev-captures-api-openapi.yml
  format: yaml
  label: snaplab-dev Captures API
  slug: snaplab-dev-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-captures-api-openapi.yml
- filename: snaplab-dev-free-tools-api-openapi.yml
  format: yaml
  label: snaplab-dev Free tools API
  slug: snaplab-dev-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-free-tools-api-openapi.yml
- filename: snaplab-dev-rendering-api-openapi.yml
  format: yaml
  label: snaplab-dev Rendering API
  slug: snaplab-dev-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-rendering-api-openapi.yml
- filename: snaplab-dev-system-api-openapi.yml
  format: yaml
  label: snaplab-dev System API
  slug: snaplab-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplab-dev/openapi/snaplab-dev-system-api-openapi.yml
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
  domain: snaplab.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 20:04:43 2027 GMT
  host: snaplab.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: snaplab-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for snaplab-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: snaplab-dev
provider_slug: snaplab-dev
slug: snaplab-dev-domain-security
source_filename: snaplab-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snaplab.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 20:04:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: snaplab.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaplab-dev/security/snaplab-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Screenshots
- PDF
- Open Graph
---
