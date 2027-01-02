---
api_specs:
- filename: needhave-io-copier-api-openapi.yml
  format: yaml
  label: Needhave Copier API
  slug: needhave-io-copier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/needhave-io/openapi/needhave-io-copier-api-openapi.yml
- filename: needhave-io-messages-api-openapi.yml
  format: yaml
  label: Needhave Messages API
  slug: needhave-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/needhave-io/openapi/needhave-io-messages-api-openapi.yml
- filename: needhave-io-posts-api-openapi.yml
  format: yaml
  label: Needhave Posts API
  slug: needhave-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/needhave-io/openapi/needhave-io-posts-api-openapi.yml
- filename: needhave-io-stats-api-openapi.yml
  format: yaml
  label: Needhave Stats API
  slug: needhave-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/needhave-io/openapi/needhave-io-stats-api-openapi.yml
- filename: needhave-io-threads-api-openapi.yml
  format: yaml
  label: Needhave Threads API
  slug: needhave-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/needhave-io/openapi/needhave-io-threads-api-openapi.yml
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
  domain: needhave.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 16:36:57 2027 GMT
  host: needhave.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Needhave Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Needhave, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Needhave
provider_slug: needhave-io
slug: needhave-io-domain-security
source_filename: needhave-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: needhave.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:36:57 2027 GMT\n  hsts: null\ndomains:\n- domain: needhave.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/needhave-io/security/needhave-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Public APIs
- No Auth
- Marketplace
- Open Data
---
