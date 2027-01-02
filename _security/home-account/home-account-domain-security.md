---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: home-account.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.home-account.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Home Account Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Home Account, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Home Account
provider_slug: home-account
slug: home-account-domain-security
source_filename: home-account-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.home-account.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: home-account.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/home-account/security/home-account-domain-security.yml
summary_line: DMARC
tags:
- Company
- Financial Services
- Fintech
- Mortgage
- Consumer Credit
- Risk Analytics
- Homeownership
- Defunct
---
