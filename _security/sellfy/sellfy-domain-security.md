---
api_specs:
- filename: sellfy-content-api-openapi.yml
  format: yaml
  label: Sellfy Content API
  slug: sellfy-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellfy/openapi/sellfy-content-api-openapi.yml
- filename: sellfy-discovery-api-openapi.yml
  format: yaml
  label: Sellfy Discovery API
  slug: sellfy-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellfy/openapi/sellfy-discovery-api-openapi.yml
- filename: sellfy-feeds-api-openapi.yml
  format: yaml
  label: Sellfy Feeds API
  slug: sellfy-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellfy/openapi/sellfy-feeds-api-openapi.yml
- filename: sellfy-licenses-api-openapi.yml
  format: yaml
  label: Sellfy Licenses API
  slug: sellfy-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellfy/openapi/sellfy-licenses-api-openapi.yml
- filename: sellfy-ping-api-openapi.yml
  format: yaml
  label: Sellfy Ping API
  slug: sellfy-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellfy/openapi/sellfy-ping-api-openapi.yml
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
  domain: sellfy.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 13 14:43:01 2027 GMT
  host: sellfy.com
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
- cert_expires: Feb 13 14:33:22 2027 GMT
  host: api.sellfy.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sellfy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sellfy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sellfy
provider_slug: sellfy
slug: sellfy-domain-security
source_filename: sellfy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sellfy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:43:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.sellfy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:33:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: sellfy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellfy/security/sellfy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Digital Products
- Software-as-a-Service
- Payments
- Creators
---
