---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: virtualhangar.com
  spf: true
hosts:
- cert_expires: Feb 12 22:29:14 2027 GMT
  host: virtualhangar.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Virtual Hangar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtual Hangar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Virtual Hangar
provider_slug: virtualhangar-com
slug: virtualhangar-com-domain-security
source_filename: virtualhangar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: virtualhangar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:29:14 2027 GMT\n  hsts: false\ndomains:\n- domain: virtualhangar.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtualhangar-com/security/virtualhangar-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Aviation
- Private-Jet
- Marketplace
- Technology
- Artificial Intelligence
---
