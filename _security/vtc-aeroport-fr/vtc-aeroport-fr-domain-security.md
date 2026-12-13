---
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vtc-aeroport.fr
  spf: true
hosts:
- cert_expires: Jan 21 12:44:54 2027 GMT
  host: vtc-aeroport.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AIT VTC Aéroport Paris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIT VTC Aéroport Paris, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AIT VTC Aéroport Paris
provider_slug: vtc-aeroport-fr
slug: vtc-aeroport-fr-domain-security
source_filename: vtc-aeroport-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vtc-aeroport.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:44:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vtc-aeroport.fr\n  dnssec: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vtc-aeroport-fr/security/vtc-aeroport-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transport
- Airport
- VTC
- France
---
