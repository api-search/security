---
api_specs:
- filename: polly-io-event-types-api-openapi.yml
  format: yaml
  label: Polly Event Types API
  slug: polly-io-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polly-io/openapi/polly-io-event-types-api-openapi.yml
- filename: polly-io-lock-confirmation-documents-api-openapi.yml
  format: yaml
  label: Polly Lock Confirmation Documents API
  slug: polly-io-lock-confirmation-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polly-io/openapi/polly-io-lock-confirmation-documents-api-openapi.yml
- filename: polly-io-mi-quotes-api-openapi.yml
  format: yaml
  label: Polly Mi Quotes API
  slug: polly-io-mi-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polly-io/openapi/polly-io-mi-quotes-api-openapi.yml
- filename: polly-io-webhooks-api-openapi.yml
  format: yaml
  label: Polly Webhooks API
  slug: polly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polly-io/openapi/polly-io-webhooks-api-openapi.yml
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
  domain: polly.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 20:52:38 2027 GMT
  host: polly.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:34:58 2027 GMT
  host: docs.polly.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Polly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Polly
provider_slug: polly-io
slug: polly-io-domain-security
source_filename: polly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:52:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.polly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polly-io/security/polly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Capital Markets
- Mortgage
- API Platform
- Artificial Intelligence
---
