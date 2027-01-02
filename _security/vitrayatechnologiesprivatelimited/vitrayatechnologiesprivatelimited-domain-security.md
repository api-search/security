---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vitrayatech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: vitrayatech.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vitrayatechnologiesprivatelimited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vitrayatechnologiesprivatelimited, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Vitrayatechnologiesprivatelimited
provider_slug: vitrayatechnologiesprivatelimited
slug: vitrayatechnologiesprivatelimited-domain-security
source_filename: vitrayatechnologiesprivatelimited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vitrayatech.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: vitrayatech.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vitrayatechnologiesprivatelimited/security/vitrayatechnologiesprivatelimited-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
