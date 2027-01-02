---
api_specs:
- filename: softwareone-items-api-openapi.yml
  format: yaml
  label: SoftwareOne Items API
  slug: softwareone-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softwareone/openapi/softwareone-items-api-openapi.yml
- filename: softwareone-listings-api-openapi.yml
  format: yaml
  label: SoftwareOne Listings API
  slug: softwareone-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softwareone/openapi/softwareone-listings-api-openapi.yml
- filename: softwareone-media-api-openapi.yml
  format: yaml
  label: SoftwareOne Media API
  slug: softwareone-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softwareone/openapi/softwareone-media-api-openapi.yml
- filename: softwareone-parameters-api-openapi.yml
  format: yaml
  label: SoftwareOne Parameters API
  slug: softwareone-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softwareone/openapi/softwareone-parameters-api-openapi.yml
- filename: softwareone-products-api-openapi.yml
  format: yaml
  label: SoftwareOne Products API
  slug: softwareone-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softwareone/openapi/softwareone-products-api-openapi.yml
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
  domain: softwareone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - github
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 19 04:40:11 2027 GMT
  host: www.softwareone.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 22:17:37 2027 GMT
  host: docs.platform.softwareone.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: api.platform.softwareone.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SoftwareOne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoftwareOne, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SoftwareOne
provider_slug: softwareone
slug: softwareone-domain-security
source_filename: softwareone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.softwareone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 04:40:11 2027 GMT\n  hsts: null\n- host: docs.platform.softwareone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:17:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.platform.softwareone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: softwareone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - github\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/softwareone/security/softwareone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Software Procurement
- Cloud Management
- License Management
- Software-as-a-Service
---
