---
api_specs:
- filename: synthient-account-api-openapi.yml
  format: yaml
  label: Synthient API Account API
  slug: synthient-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-account-api-openapi.yml
- filename: synthient-anonymizers-api-openapi.yml
  format: yaml
  label: Synthient API Anonymizers API
  slug: synthient-anonymizers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-anonymizers-api-openapi.yml
- filename: synthient-helios-api-openapi.yml
  format: yaml
  label: Synthient API Helios API
  slug: synthient-helios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-helios-api-openapi.yml
- filename: synthient-ja4t-api-openapi.yml
  format: yaml
  label: Synthient API JA4T API
  slug: synthient-ja4t-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-ja4t-api-openapi.yml
- filename: synthient-lookup-api-openapi.yml
  format: yaml
  label: Synthient API Lookup API
  slug: synthient-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-lookup-api-openapi.yml
- filename: synthient-proxies-api-openapi.yml
  format: yaml
  label: Synthient API Proxies API
  slug: synthient-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-proxies-api-openapi.yml
- filename: synthient-torrents-api-openapi.yml
  format: yaml
  label: Synthient API Torrents API
  slug: synthient-torrents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synthient/openapi/synthient-torrents-api-openapi.yml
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
  domain: synthient.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 06:19:05 2027 GMT
  host: synthient.com
  hsts: null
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
- cert_expires: Feb 20 04:04:01 2027 GMT
  host: docs.synthient.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 15 06:19:05 2027 GMT
  host: api.synthient.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Synthient API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synthient API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Synthient API
provider_slug: synthient
slug: synthient-domain-security
source_filename: synthient-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: synthient.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:19:05 2027 GMT\n  hsts: null\n- host: docs.synthient.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:04:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.synthient.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:19:05 2027 GMT\n  hsts: null\ndomains:\n- domain: synthient.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synthient/security/synthient-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IP
- Data Enrichment
- Cybersecurity
- Data
---
