---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: imolainformatica.it
  spf: true
hosts:
- cert_expires: Feb 13 06:19:01 2027 GMT
  host: imolainformatica.it
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Imola Informatica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imola Informatica, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Imola Informatica
provider_slug: imola-informatica
slug: imola-informatica-domain-security
source_filename: imola-informatica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imolainformatica.it\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:19:01 2027 GMT\n  hsts: null\ndomains:\n- domain: imolainformatica.it\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imola-informatica/security/imola-informatica-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consulting
- DevOps
- Software Architecture
- API Management
- Italy
---
