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
  domain: simplefeast.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: food.simplefeast.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Simple Feast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simple Feast, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Simple Feast
provider_slug: simple-feast
slug: simple-feast-domain-security
source_filename: simple-feast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: food.simplefeast.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: simplefeast.com\n  dnssec: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simple-feast/security/simple-feast-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Food
- Meal Kit
- Meal Delivery
- Plant-Based
- E-Commerce
- Defunct
---
