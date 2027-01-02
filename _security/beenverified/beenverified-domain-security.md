---
api_specs:
- filename: beenverified-append-api-openapi.yml
  format: yaml
  label: Beenverified Append API
  slug: beenverified-append-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beenverified/openapi/beenverified-append-api-openapi.yml
- filename: beenverified-append-sandbox-api-openapi.yml
  format: yaml
  label: Beenverified Append Sandbox API
  slug: beenverified-append-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beenverified/openapi/beenverified-append-sandbox-api-openapi.yml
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
  domain: beenverified.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.beenverified.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 16 18:16:10 2027 GMT
  host: apidocs.beenverified.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 16 18:16:10 2027 GMT
  host: api.beenverified.com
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
name: Beenverified Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beenverified, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Beenverified
provider_slug: beenverified
slug: beenverified-domain-security
source_filename: beenverified-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.beenverified.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: apidocs.beenverified.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 18:16:10 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.beenverified.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 18:16:10 2027 GMT\n  hsts: null\ndomains:\n- domain: beenverified.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beenverified/security/beenverified-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Background Checks
- People Search
- Data API
- Consumer Services
---
