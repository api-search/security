---
description: ''
domains:
- caa:
  - 9a8mfbr2.up.railway.app.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: resadock.com
  spf: false
hosts:
- cert_expires: Dec 26 12:54:15 2026 GMT
  host: resadock.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resadock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resadock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Resadock
provider_slug: resadock-com
slug: resadock-com-domain-security
source_filename: resadock-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resadock.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 12:54:15 2026 GMT\n  hsts: false\ndomains:\n- domain: resadock.com\n  dnssec: true\n  caa:\n  - 9a8mfbr2.up.railway.app.\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resadock-com/security/resadock-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Booking
- Artificial Intelligence
- MCP
- French
- Software-as-a-Service
---
