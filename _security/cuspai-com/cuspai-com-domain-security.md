---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cuspai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.cuspai.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cuspai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cuspai, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cuspai
provider_slug: cuspai-com
slug: cuspai-com-domain-security
source_filename: cuspai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cuspai.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cuspai.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cuspai-com/security/cuspai-com-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Data Analytics
- Automation
- Cloud
---
