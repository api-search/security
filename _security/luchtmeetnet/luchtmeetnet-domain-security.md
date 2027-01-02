---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: luchtmeetnet.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - postman
hosts:
- host: api-docs.luchtmeetnet.nl
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Luchtmeetnet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luchtmeetnet, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Luchtmeetnet
provider_slug: luchtmeetnet
slug: luchtmeetnet-domain-security
source_filename: luchtmeetnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api-docs.luchtmeetnet.nl\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: luchtmeetnet.nl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - amazon-ses\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luchtmeetnet/security/luchtmeetnet-domain-security.yml
summary_line: DNSSEC
tags:
- Environment
- Public APIs
---
