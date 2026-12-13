---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sonicaurastudio.com
  spf: true
hosts:
- cert_expires: Feb  6 09:26:17 2027 GMT
  host: sonicaurastudio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sonicaura Studio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonicaura Studio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Sonicaura Studio
provider_slug: sonicaurastudio-com
slug: sonicaurastudio-com-domain-security
source_filename: sonicaurastudio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sonicaurastudio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:26:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sonicaurastudio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sonicaurastudio-com/security/sonicaurastudio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Audio
- Creative
- MCP
- Studio
- Web App
---
