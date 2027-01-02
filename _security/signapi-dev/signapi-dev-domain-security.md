---
api_specs:
- filename: signapi-dev-balance-api-openapi.yml
  format: yaml
  label: Sign API Balance API
  slug: signapi-dev-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-balance-api-openapi.yml
- filename: signapi-dev-bulk-sends-api-openapi.yml
  format: yaml
  label: Sign API Bulk Sends API
  slug: signapi-dev-bulk-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-bulk-sends-api-openapi.yml
- filename: signapi-dev-deliverables-api-openapi.yml
  format: yaml
  label: Sign API Deliverables API
  slug: signapi-dev-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-deliverables-api-openapi.yml
- filename: signapi-dev-envelopes-api-openapi.yml
  format: yaml
  label: Sign API Envelopes API
  slug: signapi-dev-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-envelopes-api-openapi.yml
- filename: signapi-dev-events-api-openapi.yml
  format: yaml
  label: Sign API Events API
  slug: signapi-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-events-api-openapi.yml
- filename: signapi-dev-recipients-api-openapi.yml
  format: yaml
  label: Sign API Recipients API
  slug: signapi-dev-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-recipients-api-openapi.yml
- filename: signapi-dev-senders-api-openapi.yml
  format: yaml
  label: Sign API Senders API
  slug: signapi-dev-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-senders-api-openapi.yml
- filename: signapi-dev-signing-groups-api-openapi.yml
  format: yaml
  label: Sign API Signing Groups API
  slug: signapi-dev-signing-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-signing-groups-api-openapi.yml
- filename: signapi-dev-templates-api-openapi.yml
  format: yaml
  label: Sign API Templates API
  slug: signapi-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-templates-api-openapi.yml
- filename: signapi-dev-uploads-api-openapi.yml
  format: yaml
  label: Sign API Uploads API
  slug: signapi-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-uploads-api-openapi.yml
- filename: signapi-dev-webhooks-api-openapi.yml
  format: yaml
  label: Sign API Webhooks API
  slug: signapi-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signapi.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 06:44:23 2027 GMT
  host: signapi.dev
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
name: Sign API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sign API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Sign API
provider_slug: signapi-dev
slug: signapi-dev-domain-security
source_filename: signapi-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signapi.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signapi.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signapi-dev/security/signapi-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- E-Signature
- Documents
- PDF
- Webhook
- Embedded Signing
---
