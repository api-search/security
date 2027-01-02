---
api_specs:
- filename: presto-foundation-statement-api-openapi.yml
  format: yaml
  label: Presto Foundation Statement API
  slug: presto-foundation-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presto-foundation/openapi/presto-foundation-statement-api-openapi.yml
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
  domain: prestodb.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - github
  - google
hosts:
- cert_expires: Jan 25 17:29:26 2027 GMT
  host: www.prestodb.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 17:43:18 2027 GMT
  host: prestodb.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Presto Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Presto Foundation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Presto Foundation
provider_slug: presto-foundation
slug: presto-foundation-domain-security
source_filename: presto-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.prestodb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:29:26 2027 GMT\n  hsts: null\n- host: prestodb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:43:18 2027 GMT\n  hsts: null\ndomains:\n- domain: prestodb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - github\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/presto-foundation/security/presto-foundation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Analytics
- Big Data
- Distributed SQL
- Linux Foundation
- Open Source
- Query Engine
- SQL
---
