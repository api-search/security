---
api_specs:
- filename: mubert-price-api-openapi.yml
  format: yaml
  label: Mubert Price API
  slug: mubert-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-price-api-openapi.yml
- filename: mubert-public-api-openapi.yml
  format: yaml
  label: Mubert Public API
  slug: mubert-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-public-api-openapi.yml
- filename: mubert-public-service-api-openapi.yml
  format: yaml
  label: Mubert Public Service API
  slug: mubert-public-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-public-service-api-openapi.yml
- filename: mubert-service-api-openapi.yml
  format: yaml
  label: Mubert Service API
  slug: mubert-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-service-api-openapi.yml
- filename: mubert-stripe-api-openapi.yml
  format: yaml
  label: Mubert Stripe API
  slug: mubert-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-stripe-api-openapi.yml
- filename: mubert-subscription-api-openapi.yml
  format: yaml
  label: Mubert Subscription API
  slug: mubert-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubert/openapi/mubert-subscription-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mubert.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 12 04:58:50 2027 GMT
  host: mubert.com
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
- cert_expires: Feb 12 04:58:50 2027 GMT
  host: music-api.mubert.com
  hsts: null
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
name: Mubert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mubert, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mubert
provider_slug: mubert
slug: mubert-domain-security
source_filename: mubert-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mubert.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:58:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: music-api.mubert.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:58:50 2027 GMT\n  hsts: null\ndomains:\n- domain: mubert.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mubert/security/mubert-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Music
- Generative
- Royalty-Free
- Streaming
- Text-to-Music
- Image-to-Music
- Stems
- B2B
---
