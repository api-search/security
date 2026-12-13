---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: rlcarriers.com
  spf: true
hosts:
- cert_expires: Apr 10 23:55:28 2027 GMT
  host: www.rlcarriers.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: R+L Carriers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for R+L Carriers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: R+L Carriers
provider_slug: rl-carriers
slug: rl-carriers-domain-security
source_filename: rl-carriers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rlcarriers.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 10 23:55:28 2027 GMT\n  hsts: false\ndomains:\n- domain: rlcarriers.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rl-carriers/security/rl-carriers-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Logistics
- Freight
- Shipping
- LTL
---
