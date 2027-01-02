---
description: ''
domains:
- bimi: false
  caa:
  - immune-path.com.w.kunluncan.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: immune-path.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: immune-path.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: immune-path Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for immune-path, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: immune-path
provider_slug: immune-path
slug: immune-path-domain-security
source_filename: immune-path-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immune-path.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: immune-path.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - immune-path.com.w.kunluncan.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immune-path/security/immune-path-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Biotechnology
- Vaccines
- Immunology
- Pharmaceuticals
- Life Sciences
- Drug Development
- mRNA
- Healthcare
- China
---
