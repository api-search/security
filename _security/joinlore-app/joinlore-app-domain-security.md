---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: joinlore.app
  spf: false
hosts:
- cert_expires: Mar  4 13:07:36 2027 GMT
  host: joinlore.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Lore
provider_slug: joinlore-app
slug: joinlore-app-domain-security
source_filename: joinlore-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: joinlore.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:07:36 2027 GMT\n  hsts: false\ndomains:\n- domain: joinlore.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joinlore-app/security/joinlore-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Consumer
- Generative AI
- Artificial Intelligence
- Messaging
- Y Combinator
---
