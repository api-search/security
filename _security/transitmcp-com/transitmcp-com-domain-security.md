---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: transitmcp.com
  spf: false
hosts:
- cert_expires: Jan 14 17:37:33 2027 GMT
  host: transitmcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transit MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transit MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Transit MCP
provider_slug: transitmcp-com
slug: transitmcp-com-domain-security
source_filename: transitmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transitmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 17:37:33 2027 GMT\n  hsts: false\ndomains:\n- domain: transitmcp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transitmcp-com/security/transitmcp-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Transit
- Artificial Intelligence
- Real-Time
- Public APIs
- Transportation
---
