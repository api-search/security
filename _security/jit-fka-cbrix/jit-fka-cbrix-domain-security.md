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
  domain: jit.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.jit.io
  https: false
  https_record:
    present: false
- host: docs.jit.io
  https: false
  https_record:
    present: false
- host: api.jit.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Jit (fka Cbrix) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jit (fka Cbrix), probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jit (fka Cbrix)
provider_slug: jit-fka-cbrix
slug: jit-fka-cbrix-domain-security
source_filename: jit-fka-cbrix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jit.io\n  https_record:\n    present: false\n  https: false\n- host: docs.jit.io\n  https_record:\n    present: false\n  https: false\n- host: api.jit.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: jit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jit-fka-cbrix/security/jit-fka-cbrix-domain-security.yml
summary_line: DMARC
tags:
- Company
- Cybersecurity
- Application Security
- DevSecOps
- ASPM
- Security
- Vulnerability Management
---
