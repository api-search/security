---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "usertrust.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stopbreathethink.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: stopbreathethink.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MyLife Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyLife, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MyLife
provider_slug: mylife
slug: mylife-domain-security
source_filename: mylife-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stopbreathethink.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: stopbreathethink.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"usertrust.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mylife/security/mylife-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Meditation
- Mindfulness
- Wellness
- Mental Health
- Mobile App
- Consumer
---
