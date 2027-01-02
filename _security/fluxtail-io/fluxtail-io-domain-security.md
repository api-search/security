---
api_specs:
- filename: fluxtail-io-facets-api-openapi.yml
  format: yaml
  label: Fluxtail Facets API
  slug: fluxtail-io-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxtail-io/openapi/fluxtail-io-facets-api-openapi.yml
- filename: fluxtail-io-histogram-api-openapi.yml
  format: yaml
  label: Fluxtail Histogram API
  slug: fluxtail-io-histogram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxtail-io/openapi/fluxtail-io-histogram-api-openapi.yml
- filename: fluxtail-io-logs-api-openapi.yml
  format: yaml
  label: Fluxtail Logs API
  slug: fluxtail-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxtail-io/openapi/fluxtail-io-logs-api-openapi.yml
- filename: fluxtail-io-receivers-api-openapi.yml
  format: yaml
  label: Fluxtail Receivers API
  slug: fluxtail-io-receivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxtail-io/openapi/fluxtail-io-receivers-api-openapi.yml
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
  domain: fluxtail.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 13:47:39 2027 GMT
  host: fluxtail.io
  hsts: true
  hsts_max_age: 15724800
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
- cert_expires: Feb 14 13:47:39 2027 GMT
  host: docs.fluxtail.io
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
- cert_expires: Feb 14 13:47:39 2027 GMT
  host: stream.fluxtail.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fluxtail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fluxtail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fluxtail
provider_slug: fluxtail-io
slug: fluxtail-io-domain-security
source_filename: fluxtail-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluxtail.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:47:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.fluxtail.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:47:39 2027 GMT\n  hsts: null\n- host: stream.fluxtail.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 13:47:39 2027 GMT\n  hsts: null\ndomains:\n- domain: fluxtail.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluxtail-io/security/fluxtail-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logging
- Centralized
- MCP
- Artificial Intelligence
---
