---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: withings-mcp.com
  spf: false
hosts:
- cert_expires: Jan 11 08:55:55 2027 GMT
  host: withings-mcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Withings MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Withings MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Withings MCP
provider_slug: withings-mcp-com
slug: withings-mcp-com-domain-security
source_filename: withings-mcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withings-mcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 08:55:55 2027 GMT\n  hsts: false\ndomains:\n- domain: withings-mcp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withings-mcp-com/security/withings-mcp-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Health Data
- OAuth
- Open Source
- Remote Server
- MCP
---
