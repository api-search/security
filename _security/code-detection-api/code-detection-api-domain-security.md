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
  domain: runtime.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: codedetectionapi.runtime.dev
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Code Detection API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Code Detection API, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Code Detection API
provider_slug: code-detection-api
slug: code-detection-api-domain-security
source_filename: code-detection-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codedetectionapi.runtime.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: runtime.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/code-detection-api/security/code-detection-api-domain-security.yml
summary_line: DNSSEC
tags:
- Text Analysis
- Public APIs
---
