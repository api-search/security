---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toolhail.com
  spf: false
hosts:
- cert_expires: Feb 11 10:15:01 2027 GMT
  host: toolhail.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolHail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolHail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ToolHail
provider_slug: toolhail-com
slug: toolhail-com-domain-security
source_filename: toolhail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolhail.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 10:15:01 2027 GMT\n  hsts: false\ndomains:\n- domain: toolhail.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolhail-com/security/toolhail-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- MCP
- Tool Discovery
- Payments
---
