---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: yogamag.co.in
  spf: true
hosts:
- cert_expires: Feb  2 18:11:37 2027 GMT
  host: yogamag.co.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YogaMag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YogaMag, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: YogaMag
provider_slug: yogamag-co-in
slug: yogamag-co-in-domain-security
source_filename: yogamag-co-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yogamag.co.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:11:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: yogamag.co.in\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yogamag-co-in/security/yogamag-co-in-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Yoga
- Health
- Wellness
- Meditation
- Lifestyle
---
