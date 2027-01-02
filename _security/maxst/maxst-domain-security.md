---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: bitmax.im
  spf: true
hosts:
- cert_expires: Jan 17 04:53:53 2027 GMT
  host: bitmax.im
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Maxst Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maxst, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maxst
provider_slug: maxst
slug: maxst-domain-security
source_filename: maxst-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitmax.im\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 17 04:53:53 2027 GMT\n  hsts: false\ndomains:\n- domain: bitmax.im\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maxst/security/maxst-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Augmented Reality
- Artificial Intelligence
- Blockchain
- Industrial
- Metaverse
---
