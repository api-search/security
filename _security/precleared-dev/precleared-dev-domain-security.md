---
api_specs:
- filename: precleared-dev-agent-api-openapi.yml
  format: yaml
  label: Precleared Agent API
  slug: precleared-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-agent-api-openapi.yml
- filename: precleared-dev-check-api-openapi.yml
  format: yaml
  label: Precleared Check API
  slug: precleared-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-check-api-openapi.yml
- filename: precleared-dev-checkout-api-openapi.yml
  format: yaml
  label: Precleared Checkout API
  slug: precleared-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-checkout-api-openapi.yml
- filename: precleared-dev-gate-api-openapi.yml
  format: yaml
  label: Precleared Gate API
  slug: precleared-dev-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-gate-api-openapi.yml
- filename: precleared-dev-health-api-openapi.yml
  format: yaml
  label: Precleared Health API
  slug: precleared-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-health-api-openapi.yml
- filename: precleared-dev-hooks-api-openapi.yml
  format: yaml
  label: Precleared Hooks API
  slug: precleared-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-hooks-api-openapi.yml
- filename: precleared-dev-key-api-openapi.yml
  format: yaml
  label: Precleared Key API
  slug: precleared-dev-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-key-api-openapi.yml
- filename: precleared-dev-keys-api-openapi.yml
  format: yaml
  label: Precleared Keys API
  slug: precleared-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-keys-api-openapi.yml
- filename: precleared-dev-pay-api-openapi.yml
  format: yaml
  label: Precleared Pay API
  slug: precleared-dev-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-pay-api-openapi.yml
- filename: precleared-dev-public-key-api-openapi.yml
  format: yaml
  label: Precleared Public Key API
  slug: precleared-dev-public-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-public-key-api-openapi.yml
- filename: precleared-dev-receipt-api-openapi.yml
  format: yaml
  label: Precleared Receipt API
  slug: precleared-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-receipt-api-openapi.yml
- filename: precleared-dev-rules-api-openapi.yml
  format: yaml
  label: Precleared Rules API
  slug: precleared-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-rules-api-openapi.yml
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
  domain: precleared.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 19:33:10 2027 GMT
  host: precleared.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Precleared Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Precleared, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Precleared
provider_slug: precleared-dev
slug: precleared-dev-domain-security
source_filename: precleared-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: precleared.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: precleared.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/precleared-dev/security/precleared-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Compliance
- Email
- Marketing
- Legal
---
