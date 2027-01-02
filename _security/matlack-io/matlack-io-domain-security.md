---
api_specs:
- filename: matlack-io-account-api-openapi.yml
  format: yaml
  label: Matlack Account API
  slug: matlack-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-account-api-openapi.yml
- filename: matlack-io-customers-api-openapi.yml
  format: yaml
  label: Matlack Customers API
  slug: matlack-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-customers-api-openapi.yml
- filename: matlack-io-envelopes-api-openapi.yml
  format: yaml
  label: Matlack Envelopes API
  slug: matlack-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-envelopes-api-openapi.yml
- filename: matlack-io-me-api-openapi.yml
  format: yaml
  label: Matlack Me API
  slug: matlack-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-me-api-openapi.yml
- filename: matlack-io-openapi-json-api-openapi.yml
  format: yaml
  label: Matlack Openapi.json API
  slug: matlack-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-openapi-json-api-openapi.yml
- filename: matlack-io-proposals-api-openapi.yml
  format: yaml
  label: Matlack Proposals API
  slug: matlack-io-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-proposals-api-openapi.yml
- filename: matlack-io-templates-api-openapi.yml
  format: yaml
  label: Matlack Templates API
  slug: matlack-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-templates-api-openapi.yml
- filename: matlack-io-uploads-api-openapi.yml
  format: yaml
  label: Matlack Uploads API
  slug: matlack-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-uploads-api-openapi.yml
- filename: matlack-io-usage-api-openapi.yml
  format: yaml
  label: Matlack Usage API
  slug: matlack-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-usage-api-openapi.yml
- filename: matlack-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Matlack Webhook Deliveries API
  slug: matlack-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhook-deliveries-api-openapi.yml
- filename: matlack-io-webhooks-api-openapi.yml
  format: yaml
  label: Matlack Webhooks API
  slug: matlack-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: matlack.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 15:59:19 2027 GMT
  host: matlack.io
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
name: Matlack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Matlack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Matlack
provider_slug: matlack-io
slug: matlack-io-domain-security
source_filename: matlack-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: matlack.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:59:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: matlack.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/matlack-io/security/matlack-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Signature
- Proposals
- Quotes
- PDF
- Documents
- MCP
- Webhook
---
