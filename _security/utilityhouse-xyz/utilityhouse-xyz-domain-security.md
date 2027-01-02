---
api_specs:
- filename: utilityhouse-xyz-grants-api-openapi.yml
  format: yaml
  label: utilityhouse-xyz Grants API
  slug: utilityhouse-xyz-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityhouse-xyz/openapi/utilityhouse-xyz-grants-api-openapi.yml
- filename: utilityhouse-xyz-woo-api-openapi.yml
  format: yaml
  label: utilityhouse-xyz Woo API
  slug: utilityhouse-xyz-woo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityhouse-xyz/openapi/utilityhouse-xyz-woo-api-openapi.yml
- filename: utilityhouse-xyz-wp-updates-api-openapi.yml
  format: yaml
  label: utilityhouse-xyz Wp Updates API
  slug: utilityhouse-xyz-wp-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilityhouse-xyz/openapi/utilityhouse-xyz-wp-updates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: utilityhouse.xyz
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 05:25:33 2027 GMT
  host: utilityhouse.xyz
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
- cert_expires: Jan 23 04:38:10 2027 GMT
  host: app.utilityhouse.xyz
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
- cert_expires: Feb  1 10:21:54 2027 GMT
  host: api.utilityhouse.xyz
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
name: utilityhouse-xyz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for utilityhouse-xyz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: utilityhouse-xyz
provider_slug: utilityhouse-xyz
slug: utilityhouse-xyz-domain-security
source_filename: utilityhouse-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: utilityhouse.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:25:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.utilityhouse.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:38:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.utilityhouse.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:21:54 2027 GMT\n  hsts: null\ndomains:\n- domain: utilityhouse.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utilityhouse-xyz/security/utilityhouse-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software
- Grants
- WordPress
- WooCommerce
---
