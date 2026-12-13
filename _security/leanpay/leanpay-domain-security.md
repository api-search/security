---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: leanpay.com
  spf: true
hosts:
- host: leanpay.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Leanpay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leanpay, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Leanpay
provider_slug: leanpay
slug: leanpay-domain-security
source_filename: leanpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leanpay.com\n  https: false\ndomains:\n- domain: leanpay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leanpay/security/leanpay-domain-security.yml
summary_line: DMARC
tags:
- Fintech
- Buy Now Pay Later
- Payments
- Europe
- Lending
---
