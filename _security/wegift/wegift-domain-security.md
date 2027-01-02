---
api_specs:
- filename: wegift-balance-api-openapi.yml
  format: yaml
  label: Wegift Balance API
  slug: wegift-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-balance-api-openapi.yml
- filename: wegift-orders-api-openapi.yml
  format: yaml
  label: Wegift Orders API
  slug: wegift-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-orders-api-openapi.yml
- filename: wegift-products-api-openapi.yml
  format: yaml
  label: Wegift Products API
  slug: wegift-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-products-api-openapi.yml
- filename: wegift-shop-api-openapi.yml
  format: yaml
  label: Wegift Shop API
  slug: wegift-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-shop-api-openapi.yml
- filename: wegift-utility-api-openapi.yml
  format: yaml
  label: Wegift Utility API
  slug: wegift-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-utility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:eng-team@runa.io"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: runa.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - postman
hosts:
- cert_expires: Jan 31 16:38:21 2027 GMT
  host: runa.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 16:39:27 2027 GMT
  host: developer.runa.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 10:24:28 2027 GMT
  host: api.runa.io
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
name: Wegift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wegift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Wegift
provider_slug: wegift
slug: wegift-domain-security
source_filename: wegift-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runa.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:38:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.runa.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 16:39:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.runa.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 10:24:28 2027 GMT\n  hsts: null\ndomains:\n- domain: runa.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:eng-team@runa.io\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"\
  comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wegift/security/wegift-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
