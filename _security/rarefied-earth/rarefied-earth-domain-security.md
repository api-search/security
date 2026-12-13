---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rarefied.earth
  spf: true
hosts:
- cert_expires: Jan 19 17:08:11 2027 GMT
  host: rarefied.earth
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rarefied Earth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rarefied Earth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rarefied Earth
provider_slug: rarefied-earth
slug: rarefied-earth-domain-security
source_filename: rarefied-earth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rarefied.earth\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:08:11 2027 GMT\n  hsts: false\ndomains:\n- domain: rarefied.earth\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rarefied-earth/security/rarefied-earth-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Engineering
- Automation
- Civil Engineering
- Consulting
---
