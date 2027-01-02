---
description: ''
domains:
- bimi: false
  caa:
  - ;; connection timed out; no servers could be reached
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: buildcheck.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: buildcheck.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Buildcheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buildcheck, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Buildcheck
provider_slug: buildcheck
slug: buildcheck-domain-security
source_filename: buildcheck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buildcheck.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: buildcheck.com\n  dnssec: true\n  caa:\n  - ;; connection timed out; no servers could be reached\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buildcheck/security/buildcheck-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Construction
- Construction Technology
- Inspection
- Quality Assurance
- Field Service Management
- Checklists
- Software-as-a-Service
- Artificial Intelligence
- Sweden
---
