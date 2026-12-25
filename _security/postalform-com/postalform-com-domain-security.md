---
api_specs:
- filename: postalform-com-api-keys-api-openapi.yml
  format: yaml
  label: PostalForm Api Keys API
  slug: postalform-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-api-keys-api-openapi.yml
- filename: postalform-com-credits-api-openapi.yml
  format: yaml
  label: PostalForm Credits API
  slug: postalform-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-credits-api-openapi.yml
- filename: postalform-com-documents-api-openapi.yml
  format: yaml
  label: PostalForm Documents API
  slug: postalform-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-documents-api-openapi.yml
- filename: postalform-com-letters-api-openapi.yml
  format: yaml
  label: PostalForm Letters API
  slug: postalform-com-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-letters-api-openapi.yml
- filename: postalform-com-machine-api-openapi.yml
  format: yaml
  label: PostalForm Machine API
  slug: postalform-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-machine-api-openapi.yml
- filename: postalform-com-postcards-api-openapi.yml
  format: yaml
  label: PostalForm Postcards API
  slug: postalform-com-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-postcards-api-openapi.yml
- filename: postalform-com-return-receipts-api-openapi.yml
  format: yaml
  label: PostalForm Return Receipts API
  slug: postalform-com-return-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-return-receipts-api-openapi.yml
- filename: postalform-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: PostalForm Webhook Endpoints API
  slug: postalform-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-webhook-endpoints-api-openapi.yml
- filename: postalform-com-webhook-events-api-openapi.yml
  format: yaml
  label: PostalForm Webhook Events API
  slug: postalform-com-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-webhook-events-api-openapi.yml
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
  domain: postalform.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 07:04:51 2027 GMT
  host: postalform.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 26 07:04:06 2027 GMT
  host: projects.postalform.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PostalForm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostalForm, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PostalForm
provider_slug: postalform-com
slug: postalform-com-domain-security
source_filename: postalform-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postalform.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 07:04:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: projects.postalform.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:04:06 2027 GMT\n  hsts: false\ndomains:\n- domain: postalform.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postalform-com/security/postalform-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Physical Mail
- Print & Mail
- Postal Mail
- Certified Mail
- Documents
- Agents
- Agentic Commerce
- MCP
- A2A
- x402
- Machine Payments
- Webhook
- Agent-Native
- United States
---
