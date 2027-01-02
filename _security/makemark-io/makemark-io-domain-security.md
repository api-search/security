---
api_specs:
- filename: makemark-io-billing-api-openapi.yml
  format: yaml
  label: Mark Billing API
  slug: makemark-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-billing-api-openapi.yml
- filename: makemark-io-capture-api-openapi.yml
  format: yaml
  label: Mark Capture API
  slug: makemark-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-capture-api-openapi.yml
- filename: makemark-io-checkout-api-openapi.yml
  format: yaml
  label: Mark Checkout API
  slug: makemark-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-checkout-api-openapi.yml
- filename: makemark-io-details-api-openapi.yml
  format: yaml
  label: Mark Details API
  slug: makemark-io-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-details-api-openapi.yml
- filename: makemark-io-events-api-openapi.yml
  format: yaml
  label: Mark Events API
  slug: makemark-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-events-api-openapi.yml
- filename: makemark-io-identities-api-openapi.yml
  format: yaml
  label: Mark Identities API
  slug: makemark-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-identities-api-openapi.yml
- filename: makemark-io-keys-api-openapi.yml
  format: yaml
  label: Mark Keys API
  slug: makemark-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-keys-api-openapi.yml
- filename: makemark-io-libraries-api-openapi.yml
  format: yaml
  label: Mark Libraries API
  slug: makemark-io-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-libraries-api-openapi.yml
- filename: makemark-io-offers-api-openapi.yml
  format: yaml
  label: Mark Offers API
  slug: makemark-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-offers-api-openapi.yml
- filename: makemark-io-orgs-api-openapi.yml
  format: yaml
  label: Mark Orgs API
  slug: makemark-io-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-orgs-api-openapi.yml
- filename: makemark-io-proof-api-openapi.yml
  format: yaml
  label: Mark Proof API
  slug: makemark-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proof-api-openapi.yml
- filename: makemark-io-proofs-api-openapi.yml
  format: yaml
  label: Mark Proofs API
  slug: makemark-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-proofs-api-openapi.yml
- filename: makemark-io-releases-api-openapi.yml
  format: yaml
  label: Mark Releases API
  slug: makemark-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-releases-api-openapi.yml
- filename: makemark-io-search-api-openapi.yml
  format: yaml
  label: Mark Search API
  slug: makemark-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-search-api-openapi.yml
- filename: makemark-io-verify-api-openapi.yml
  format: yaml
  label: Mark Verify API
  slug: makemark-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makemark-io/openapi/makemark-io-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: makemark.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 15:08:23 2027 GMT
  host: makemark.io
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
name: Mark Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mark, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mark
provider_slug: makemark-io
slug: makemark-io-domain-security
source_filename: makemark-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: makemark.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:08:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: makemark.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/makemark-io/security/makemark-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Content Authenticity
- Timestamping
- Digital Signature
- Provenance
- Verification
- MCP
- AI Agents
---
