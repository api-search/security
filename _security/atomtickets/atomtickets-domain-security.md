---
api_specs:
- filename: atomtickets-partner-api-openapi.yml
  format: yaml
  label: Atomtickets Partner API
  slug: atomtickets-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomtickets/openapi/atomtickets-partner-api-openapi.yml
- filename: atomtickets-ping-api-openapi.yml
  format: yaml
  label: Atomtickets Ping API
  slug: atomtickets-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atomtickets/openapi/atomtickets-ping-api-openapi.yml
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
  domain: atomtickets.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - globalsign
  - google
hosts:
- cert_expires: May 29 23:59:59 2027 GMT
  host: www.atomtickets.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 12:26:15 2027 GMT
  host: developers.atomtickets.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 14:58:11 2027 GMT
  host: api-beta.atomtickets.com
  hsts: null
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atomtickets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atomtickets, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Atomtickets
provider_slug: atomtickets
slug: atomtickets-domain-security
source_filename: atomtickets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.atomtickets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.atomtickets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-beta.atomtickets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 14:58:11 2027 GMT\n  hsts: null\ndomains:\n- domain: atomtickets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atomtickets/security/atomtickets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ticketing
- Event
- Payments
---
