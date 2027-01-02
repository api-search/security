---
api_specs:
- filename: invowerk-dev-account-api-openapi.yml
  format: yaml
  label: invowerk Account API
  slug: invowerk-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-account-api-openapi.yml
- filename: invowerk-dev-generation-api-openapi.yml
  format: yaml
  label: invowerk Generation API
  slug: invowerk-dev-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-generation-api-openapi.yml
- filename: invowerk-dev-rendering-api-openapi.yml
  format: yaml
  label: invowerk Rendering API
  slug: invowerk-dev-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-rendering-api-openapi.yml
- filename: invowerk-dev-rules-api-openapi.yml
  format: yaml
  label: invowerk Rules API
  slug: invowerk-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-rules-api-openapi.yml
- filename: invowerk-dev-transform-api-openapi.yml
  format: yaml
  label: invowerk Transform API
  slug: invowerk-dev-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-transform-api-openapi.yml
- filename: invowerk-dev-validation-api-openapi.yml
  format: yaml
  label: invowerk Validation API
  slug: invowerk-dev-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-validation-api-openapi.yml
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
  domain: invowerk.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 14:33:05 2027 GMT
  host: invowerk.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 14:33:07 2027 GMT
  host: api.invowerk.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: invowerk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for invowerk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: invowerk
provider_slug: invowerk-dev
slug: invowerk-dev-domain-security
source_filename: invowerk-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invowerk.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:33:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.invowerk.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:33:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: invowerk.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invowerk-dev/security/invowerk-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Invoicing
- E-invoice
- PDF
- Germany
---
