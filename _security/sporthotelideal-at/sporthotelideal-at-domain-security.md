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
  domain: sporthotelideal.at
  spf: true
hosts:
- cert_expires: Feb  6 02:53:44 2027 GMT
  host: sporthotelideal.at
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sporthotel IDEAL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sporthotel IDEAL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sporthotel IDEAL
provider_slug: sporthotelideal-at
slug: sporthotelideal-at-domain-security
source_filename: sporthotelideal-at-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sporthotelideal.at\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:53:44 2027 GMT\n  hsts: false\ndomains:\n- domain: sporthotelideal.at\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sporthotelideal-at/security/sporthotelideal-at-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hospitality
- Hotels
- Tourism
- Austria
- Ski
---
