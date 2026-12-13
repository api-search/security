---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kitmanlabs.com
  spf: true
hosts:
- cert_expires: Jan 21 15:51:39 2027 GMT
  host: www.kitmanlabs.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kitman Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kitman Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kitman Labs
provider_slug: kitman-labs
slug: kitman-labs-domain-security
source_filename: kitman-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kitmanlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:51:39 2027 GMT\n  hsts: false\ndomains:\n- domain: kitmanlabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kitman-labs/security/kitman-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sports
- Analytics
- Data Integration
- Athlete Health
---
