---
api_specs:
- filename: thirdmade-net-shelf-api-openapi.yml
  format: yaml
  label: ThirdMade Shelf API
  slug: thirdmade-net-shelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thirdmade-net/openapi/thirdmade-net-shelf-api-openapi.yml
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
  domain: thirdmade.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 00:54:05 2027 GMT
  host: thirdmade.net
  hsts: true
  hsts_max_age: 15552000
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
- host: shelf.thirdmade.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ThirdMade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThirdMade, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThirdMade
provider_slug: thirdmade-net
slug: thirdmade-net-domain-security
source_filename: thirdmade-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thirdmade.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:54:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: shelf.thirdmade.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: thirdmade.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thirdmade-net/security/thirdmade-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
