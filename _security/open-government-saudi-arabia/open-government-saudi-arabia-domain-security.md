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
  domain: data.gov.sa
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: data.gov.sa
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Government, Saudi Arabia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Government, Saudi Arabia, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Open Government, Saudi Arabia
provider_slug: open-government-saudi-arabia
slug: open-government-saudi-arabia-domain-security
source_filename: open-government-saudi-arabia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: data.gov.sa\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: data.gov.sa\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-government-saudi-arabia/security/open-government-saudi-arabia-domain-security.yml
summary_line: DNSSEC
tags:
- Government
- Public APIs
---
