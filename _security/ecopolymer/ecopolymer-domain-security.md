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
  domain: ecopolymer.com
  spf: true
hosts:
- cert_expires: Dec 13 14:44:25 2026 GMT
  host: www.ecopolymer.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ecopolymer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecopolymer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ecopolymer
provider_slug: ecopolymer
slug: ecopolymer-domain-security
source_filename: ecopolymer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecopolymer.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 13 14:44:25 2026 GMT\n  hsts: false\ndomains:\n- domain: ecopolymer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecopolymer/security/ecopolymer-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Manufacturing
- Water Treatment
- Equipment
- Russia
- Industrial
---
