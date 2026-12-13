---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sponsorfinder.io
  spf: true
hosts:
- cert_expires: Feb  9 22:22:51 2027 GMT
  host: sponsorfinder.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sponsor Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sponsor Finder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sponsor Finder
provider_slug: sponsorfinder-io
slug: sponsorfinder-io-domain-security
source_filename: sponsorfinder-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sponsorfinder.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:22:51 2027 GMT\n  hsts: false\ndomains:\n- domain: sponsorfinder.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sponsorfinder-io/security/sponsorfinder-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Immigration
- AI Assistant
---
