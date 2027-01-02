---
api_specs:
- filename: vooks-bulk-api-openapi.yml
  format: yaml
  label: Vooks Bulk API
  slug: vooks-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-bulk-api-openapi.yml
- filename: vooks-catalog-api-openapi.yml
  format: yaml
  label: Vooks Catalog API
  slug: vooks-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-catalog-api-openapi.yml
- filename: vooks-pricing-api-openapi.yml
  format: yaml
  label: Vooks Pricing API
  slug: vooks-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-pricing-api-openapi.yml
- filename: vooks-sandbox-api-openapi.yml
  format: yaml
  label: Vooks Sandbox API
  slug: vooks-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-sandbox-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vooks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - dropbox
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 04:31:53 2027 GMT
  host: vooks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vooks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vooks
provider_slug: vooks
slug: vooks-domain-security
source_filename: vooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vooks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 04:31:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vooks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vooks/security/vooks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
