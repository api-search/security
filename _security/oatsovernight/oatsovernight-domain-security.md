---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: oatsovernight.com
  spf: true
hosts:
- cert_expires: Feb 21 23:25:26 2027 GMT
  host: oatsovernight.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oatsovernight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oatsovernight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oatsovernight
provider_slug: oatsovernight
slug: oatsovernight-domain-security
source_filename: oatsovernight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oatsovernight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:25:26 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: oatsovernight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oatsovernight/security/oatsovernight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Food
- Subscription
- Breakfast
- Health
---
