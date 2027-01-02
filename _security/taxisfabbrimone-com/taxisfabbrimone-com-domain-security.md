---
api_specs:
- filename: taxisfabbrimone-com-estimation-trajet-api-openapi.yml
  format: yaml
  label: Taxis Fabbrimone Estimation Trajet API
  slug: taxisfabbrimone-com-estimation-trajet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxisfabbrimone-com/openapi/taxisfabbrimone-com-estimation-trajet-api-openapi.yml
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
  domain: taxisfabbrimone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 26 18:00:29 2027 GMT
  host: taxisfabbrimone.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taxis Fabbrimone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taxis Fabbrimone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Taxis Fabbrimone
provider_slug: taxisfabbrimone-com
slug: taxisfabbrimone-com-domain-security
source_filename: taxisfabbrimone-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taxisfabbrimone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:00:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: taxisfabbrimone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taxisfabbrimone-com/security/taxisfabbrimone-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Taxi
- Transportation
- Belgium
- Multilingual
- Airport Transfers
---
