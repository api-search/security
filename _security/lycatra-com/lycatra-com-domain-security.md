---
api_specs:
- filename: lycatra-com-cart-api-openapi.yml
  format: yaml
  label: Lycatra Cart API
  slug: lycatra-com-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-cart-api-openapi.yml
- filename: lycatra-com-carts-api-openapi.yml
  format: yaml
  label: Lycatra Carts API
  slug: lycatra-com-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-carts-api-openapi.yml
- filename: lycatra-com-categories-api-openapi.yml
  format: yaml
  label: Lycatra Categories API
  slug: lycatra-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-categories-api-openapi.yml
- filename: lycatra-com-products-api-openapi.yml
  format: yaml
  label: Lycatra Products API
  slug: lycatra-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-products-api-openapi.yml
- filename: lycatra-com-requests-api-openapi.yml
  format: yaml
  label: Lycatra Requests API
  slug: lycatra-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-requests-api-openapi.yml
- filename: lycatra-com-shops-api-openapi.yml
  format: yaml
  label: Lycatra Shops API
  slug: lycatra-com-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-shops-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lycatra.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  2 02:36:14 2027 GMT
  host: lycatra.com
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
- cert_expires: Mar  2 02:36:14 2027 GMT
  host: dev.lycatra.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lycatra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lycatra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lycatra
provider_slug: lycatra-com
slug: lycatra-com-domain-security
source_filename: lycatra-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lycatra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.lycatra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 02:36:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lycatra.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lycatra-com/security/lycatra-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Film
- Rentals
- Equipment
- Swiss
---
