---
api_specs:
- filename: esimgo-catalogue-api-openapi.yml
  format: yaml
  label: eSIM Go Catalogue API
  slug: esimgo-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-catalogue-api-openapi.yml
- filename: esimgo-esims-api-openapi.yml
  format: yaml
  label: eSIM Go eSIMs API
  slug: esimgo-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-esims-api-openapi.yml
- filename: esimgo-inventory-api-openapi.yml
  format: yaml
  label: eSIM Go Inventory API
  slug: esimgo-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-inventory-api-openapi.yml
- filename: esimgo-networks-api-openapi.yml
  format: yaml
  label: eSIM Go Networks API
  slug: esimgo-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-networks-api-openapi.yml
- filename: esimgo-orders-api-openapi.yml
  format: yaml
  label: eSIM Go Orders API
  slug: esimgo-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-orders-api-openapi.yml
- filename: esimgo-organisation-api-openapi.yml
  format: yaml
  label: eSIM Go Organisation API
  slug: esimgo-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimgo/openapi/esimgo-organisation-api-openapi.yml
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
  domain: esim-go.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Jan 23 17:31:09 2027 GMT
  host: www.esim-go.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 16:17:56 2027 GMT
  host: docs.esim-go.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 02:32:09 2027 GMT
  host: api.esim-go.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: eSIM Go Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for eSIM Go, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: eSIM Go
provider_slug: esimgo
slug: esimgo-domain-security
source_filename: esimgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.esim-go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:31:09 2027 GMT\n  hsts: false\n- host: docs.esim-go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:17:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.esim-go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:32:09 2027 GMT\n  hsts: null\ndomains:\n- domain: esim-go.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/esimgo/security/esimgo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- eSIM
- Connectivity
- Travel Data
- Telecommunications
- Mobile
---
