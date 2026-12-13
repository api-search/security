---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: flaunt.com
  spf: false
hosts:
- cert_expires: Jan 26 19:24:36 2027 GMT
  host: www.flaunt.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flaunt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flaunt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Flaunt
provider_slug: flaunt
slug: flaunt-domain-security
source_filename: flaunt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flaunt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:24:36 2027 GMT\n  hsts: false\ndomains:\n- domain: flaunt.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flaunt/security/flaunt-domain-security.yml
summary_line: TLSv1.3
tags:
- Magazine
- Art
- Fashion
- Music
- Event
---
