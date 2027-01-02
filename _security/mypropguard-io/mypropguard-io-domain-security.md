---
api_specs:
- filename: mypropguard-io-datasets-api-openapi.yml
  format: yaml
  label: MyPropEdge Datasets API
  slug: mypropguard-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mypropguard-io/openapi/mypropguard-io-datasets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mypropguard.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 11:17:04 2027 GMT
  host: edge.mypropguard.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyPropEdge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyPropEdge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MyPropEdge
provider_slug: mypropguard-io
slug: mypropguard-io-domain-security
source_filename: mypropguard-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edge.mypropguard.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:17:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mypropguard.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mypropguard-io/security/mypropguard-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Prop Firm
- Research
- Artificial Intelligence
- Trading
---
