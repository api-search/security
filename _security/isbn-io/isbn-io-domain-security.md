---
api_specs:
- filename: isbn-io-barcode-api-openapi.yml
  format: yaml
  label: isbn.io Barcode API
  slug: isbn-io-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-barcode-api-openapi.yml
- filename: isbn-io-citations-api-openapi.yml
  format: yaml
  label: isbn.io Citations API
  slug: isbn-io-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-citations-api-openapi.yml
- filename: isbn-io-downloads-api-openapi.yml
  format: yaml
  label: isbn.io Downloads API
  slug: isbn-io-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-downloads-api-openapi.yml
- filename: isbn-io-records-api-openapi.yml
  format: yaml
  label: isbn.io Records API
  slug: isbn-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-records-api-openapi.yml
- filename: isbn-io-search-api-openapi.yml
  format: yaml
  label: isbn.io Search API
  slug: isbn-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: isbn.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 18:01:12 2027 GMT
  host: isbn.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: isbn.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for isbn.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: isbn.io
provider_slug: isbn-io
slug: isbn-io-domain-security
source_filename: isbn-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isbn.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:01:12 2027 GMT\n  hsts: false\ndomains:\n- domain: isbn.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isbn-io/security/isbn-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Books
- ISBN
- Bibliographic Data
- Library
- Metadata
- Open Data
- Citations
- MCP
---
