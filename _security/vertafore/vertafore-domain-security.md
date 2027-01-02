---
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
  domain: vertafore.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 15 09:47:18 2027 GMT
  host: www.vertafore.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: developer.vertafore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: api.vertafore.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vertafore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vertafore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vertafore
provider_slug: vertafore
slug: vertafore-domain-security
source_filename: vertafore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vertafore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:47:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developer.vertafore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\n- host: api.vertafore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vertafore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vertafore/security/vertafore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Insurtech
- Agency Management
- Property and Casualty
- AMS360
- Sagitta
- Image Right
- Comparative Rating
---
