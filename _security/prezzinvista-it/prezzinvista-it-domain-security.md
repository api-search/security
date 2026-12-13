---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prezzinvista.it
  spf: true
hosts:
- cert_expires: Jan  5 06:37:23 2027 GMT
  host: prezzinvista.it
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: prezzinvista-it Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for prezzinvista-it, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: prezzinvista-it
provider_slug: prezzinvista-it
slug: prezzinvista-it-domain-security
source_filename: prezzinvista-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prezzinvista.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 06:37:23 2027 GMT\n  hsts: null\ndomains:\n- domain: prezzinvista.it\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prezzinvista-it/security/prezzinvista-it-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
