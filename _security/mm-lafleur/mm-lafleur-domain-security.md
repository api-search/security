---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mmlafleur.com
  spf: true
hosts:
- cert_expires: Mar  1 22:46:04 2027 GMT
  host: mmlafleur.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: M.M.LaFleur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for M.M.LaFleur, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: M.M.LaFleur
provider_slug: mm-lafleur
slug: mm-lafleur-domain-security
source_filename: mm-lafleur-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mmlafleur.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:46:04 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: mmlafleur.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mm-lafleur/security/mm-lafleur-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fashion
- Retail
- Women's Clothing
- E-Commerce
- Lifestyle
---
