---
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: astronauts.id
  spf: true
hosts:
- cert_expires: Jan 15 08:02:41 2027 GMT
  host: www.astronauts.id
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Astro Sea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astro Sea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Astro Sea
provider_slug: astro-sea
slug: astro-sea-domain-security
source_filename: astro-sea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.astronauts.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 08:02:41 2027 GMT\n  hsts: false\ndomains:\n- domain: astronauts.id\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astro-sea/security/astro-sea-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Quick Commerce
- E-Commerce
- Grocery Delivery
- Retail
- Consumer
- Indonesia
- Mobile App
---
