---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wildboocha.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: wildboocha.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rawsome Pte. Ltd. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rawsome Pte. Ltd., probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rawsome Pte. Ltd.
provider_slug: rawsome-pte-ltd
slug: rawsome-pte-ltd-domain-security
source_filename: rawsome-pte-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wildboocha.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wildboocha.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rawsome-pte-ltd/security/rawsome-pte-ltd-domain-security.yml
summary_line: DMARC
tags:
- Company
- Beverages
- Kombucha
- Food and Beverage
- E-Commerce
- Health and Wellness
- Singapore
- Consumer Packaged Goods
---
