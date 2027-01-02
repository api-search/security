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
  dnssec: true
  dnssec_validated: false
  domain: berkshiregrey.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - openai
  - slack
hosts:
- cert_expires: Mar  3 22:05:39 2027 GMT
  host: www.berkshiregrey.com
  hsts: true
  hsts_max_age: 25920001
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Berkshire Grey Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Berkshire Grey, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Berkshire Grey
provider_slug: berkshire-grey
slug: berkshire-grey-domain-security
source_filename: berkshire-grey-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.berkshiregrey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 22:05:39 2027 GMT\n  hsts: true\n  hsts_max_age: 25920001\ndomains:\n- domain: berkshiregrey.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/berkshire-grey/security/berkshire-grey-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Robotics
- Warehouse Automation
- Fulfillment Automation
- Pick And Place
- Parcel Sortation
- Mobile Robotics
- Material Handling
- Trailer Unloading
- E-Commerce Fulfillment
- Retail Replenishment
- Supply Chain
- Logistics
- Artificial Intelligence
- SoftBank
---
