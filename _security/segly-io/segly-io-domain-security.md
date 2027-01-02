---
api_specs:
- filename: segly-io-api-keys-api-openapi.yml
  format: yaml
  label: Segly Api Keys API
  slug: segly-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-api-keys-api-openapi.yml
- filename: segly-io-capabilities-api-openapi.yml
  format: yaml
  label: Segly Capabilities API
  slug: segly-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-capabilities-api-openapi.yml
- filename: segly-io-credit-packs-api-openapi.yml
  format: yaml
  label: Segly Credit Packs API
  slug: segly-io-credit-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-credit-packs-api-openapi.yml
- filename: segly-io-layer-predictions-api-openapi.yml
  format: yaml
  label: Segly Layer Predictions API
  slug: segly-io-layer-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-layer-predictions-api-openapi.yml
- filename: segly-io-openapi-json-api-openapi.yml
  format: yaml
  label: Segly Openapi.json API
  slug: segly-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-openapi-json-api-openapi.yml
- filename: segly-io-payment-capabilities-api-openapi.yml
  format: yaml
  label: Segly Payment Capabilities API
  slug: segly-io-payment-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-payment-capabilities-api-openapi.yml
- filename: segly-io-segmentations-api-openapi.yml
  format: yaml
  label: Segly Segmentations API
  slug: segly-io-segmentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-segmentations-api-openapi.yml
- filename: segly-io-uploads-api-openapi.yml
  format: yaml
  label: Segly Uploads API
  slug: segly-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-uploads-api-openapi.yml
- filename: segly-io-well-known-api-openapi.yml
  format: yaml
  label: Segly .well Known API
  slug: segly-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segly-io/openapi/segly-io-well-known-api-openapi.yml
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
  domain: segly.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 08:38:05 2027 GMT
  host: segly.io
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
- cert_expires: Jan 26 08:38:05 2027 GMT
  host: api.segly.io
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
name: Segly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Segly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Segly
provider_slug: segly-io
slug: segly-io-domain-security
source_filename: segly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: segly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:38:05 2027 GMT\n  hsts: false\n- host: api.segly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:38:05 2027 GMT\n  hsts: null\ndomains:\n- domain: segly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/segly-io/security/segly-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Animation
- Graphics
- Layer Separation
- Tools
---
