---
api_specs:
- filename: ecocitizenz-com-openapi-generated.yml
  format: yaml
  label: EcoCitizenz API
  slug: ecocitizenz-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocitizenz-com/openapi/_ae-authored/ecocitizenz-com-openapi-generated.yml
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
  domain: ecocitizenz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - openai
hosts:
- cert_expires: Jan 17 04:14:34 2027 GMT
  host: www.ecocitizenz.com
  hsts: true
  hsts_max_age: 7889238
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
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: developers.ecocitizenz.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 06:10:05 2027 GMT
  host: ecocitizenz.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EcoCitizenz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EcoCitizenz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EcoCitizenz
provider_slug: ecocitizenz-com
slug: ecocitizenz-com-domain-security
source_filename: ecocitizenz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecocitizenz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 04:14:34 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\n- host: developers.ecocitizenz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: ecocitizenz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:10:05 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: ecocitizenz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecocitizenz-com/security/ecocitizenz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Trust
- Security
- Platform
- Enterprise
---
