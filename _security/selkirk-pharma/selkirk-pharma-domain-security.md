---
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
  domain: selkirkpharma.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - docusign
hosts:
- host: www.selkirkpharma.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Selkirk Pharma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Selkirk Pharma, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Selkirk Pharma
provider_slug: selkirk-pharma
slug: selkirk-pharma-domain-security
source_filename: selkirk-pharma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.selkirkpharma.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: selkirkpharma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - docusign\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/selkirk-pharma/security/selkirk-pharma-domain-security.yml
summary_line: DMARC
tags:
- Company
- Pharmaceuticals
- Contract Manufacturing
- CDMO
- Sterile Injectables
- Aseptic Fill Finish
- Biologics
- Life Sciences
- Clinical Trials
- Manufacturing
---
