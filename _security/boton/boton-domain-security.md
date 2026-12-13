---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: botonapp.com
  spf: true
hosts:
- cert_expires: Feb 10 18:34:28 2027 GMT
  host: www.botonapp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boton, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Boton
provider_slug: boton
slug: boton-domain-security
source_filename: boton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.botonapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:34:28 2027 GMT\n  hsts: false\ndomains:\n- domain: botonapp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boton/security/boton-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
