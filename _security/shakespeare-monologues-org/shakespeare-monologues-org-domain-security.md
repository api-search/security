---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shakespeare-monologues.org
  spf: true
hosts:
- cert_expires: Jan 21 02:01:55 2027 GMT
  host: shakespeare-monologues.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shakespeare Monologues Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shakespeare Monologues, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Shakespeare Monologues
provider_slug: shakespeare-monologues-org
slug: shakespeare-monologues-org-domain-security
source_filename: shakespeare-monologues-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shakespeare-monologues.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 02:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: shakespeare-monologues.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shakespeare-monologues-org/security/shakespeare-monologues-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Shakespeare
- Monologues
- Literature
- Theater
- Education
---
