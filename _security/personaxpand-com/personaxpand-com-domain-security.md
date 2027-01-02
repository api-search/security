---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: personaxpand.com
  spf: true
hosts:
- cert_expires: Jan 20 16:52:57 2027 GMT
  host: personaxpand.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PersonaXpand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PersonaXpand, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PersonaXpand
provider_slug: personaxpand-com
slug: personaxpand-com-domain-security
source_filename: personaxpand-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: personaxpand.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:52:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: personaxpand.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/personaxpand-com/security/personaxpand-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing and Advertising
- Social Media
- Social Media Management
- MCP
- AI Assistant
- Analytics
---
