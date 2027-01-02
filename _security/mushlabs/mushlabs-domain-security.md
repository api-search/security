---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: infiniteroots.com
  spf: true
hosts:
- cert_expires: Feb 17 13:47:14 2027 GMT
  host: www.infiniteroots.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mushlabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mushlabs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Mushlabs
provider_slug: mushlabs
slug: mushlabs-domain-security
source_filename: mushlabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infiniteroots.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 13:47:14 2027 GMT\n  hsts: false\ndomains:\n- domain: infiniteroots.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mushlabs/security/mushlabs-domain-security.yml
summary_line: TLSv1.3
tags:
- Food Ingredients
- Mycelium
- Sustainable Food
- Proteins
- Fermentation
---
