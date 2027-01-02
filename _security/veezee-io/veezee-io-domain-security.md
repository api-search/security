---
api_specs:
- filename: veezee-io-checkout-api-openapi.yml
  format: yaml
  label: veezee-io Checkout API
  slug: veezee-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-checkout-api-openapi.yml
- filename: veezee-io-claim-api-openapi.yml
  format: yaml
  label: veezee-io Claim API
  slug: veezee-io-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-claim-api-openapi.yml
- filename: veezee-io-keys-api-openapi.yml
  format: yaml
  label: veezee-io Keys API
  slug: veezee-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-keys-api-openapi.yml
- filename: veezee-io-portal-api-openapi.yml
  format: yaml
  label: veezee-io Portal API
  slug: veezee-io-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-portal-api-openapi.yml
- filename: veezee-io-recover-api-openapi.yml
  format: yaml
  label: veezee-io Recover API
  slug: veezee-io-recover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-recover-api-openapi.yml
- filename: veezee-io-reddit-api-openapi.yml
  format: yaml
  label: veezee-io Reddit API
  slug: veezee-io-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-reddit-api-openapi.yml
- filename: veezee-io-rekey-api-openapi.yml
  format: yaml
  label: veezee-io Rekey API
  slug: veezee-io-rekey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-rekey-api-openapi.yml
- filename: veezee-io-usage-api-openapi.yml
  format: yaml
  label: veezee-io Usage API
  slug: veezee-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-usage-api-openapi.yml
- filename: veezee-io-x-api-openapi.yml
  format: yaml
  label: veezee-io X API
  slug: veezee-io-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-x-api-openapi.yml
- filename: veezee-io-linked-in-api-openapi.yml
  format: yaml
  label: veezee-io Linked In API
  slug: veezee-io-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veezee-io/openapi/veezee-io-linked-in-api-openapi.yml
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
  domain: veezee.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb  3 17:21:45 2027 GMT
  host: veezee.io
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
- cert_expires: Feb  3 17:03:25 2027 GMT
  host: api.veezee.io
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
name: veezee-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for veezee-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: veezee-io
provider_slug: veezee-io
slug: veezee-io-domain-security
source_filename: veezee-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veezee.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:21:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.veezee.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:03:25 2027 GMT\n  hsts: null\ndomains:\n- domain: veezee.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veezee-io/security/veezee-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data
- Data Enrichment
- Social Media
- Search
---
