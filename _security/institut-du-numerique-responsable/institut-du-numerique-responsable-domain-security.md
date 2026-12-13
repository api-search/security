---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: institutnr.org
  spf: true
hosts:
- cert_expires: Jan  1 21:41:00 2027 GMT
  host: institutnr.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Institut du Numérique Responsable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Institut du Numérique Responsable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Institut du Numérique Responsable
provider_slug: institut-du-numerique-responsable
slug: institut-du-numerique-responsable-domain-security
source_filename: institut-du-numerique-responsable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: institutnr.org\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  1 21:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: institutnr.org\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/institut-du-numerique-responsable/security/institut-du-numerique-responsable-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Company
- Non-Profit
- Green IT
- Sustainability
- Eco-Design
- Responsible AI
- Open Source
---
