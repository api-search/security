---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slidev-mcp.org
  spf: true
hosts:
- cert_expires: Dec 26 09:57:21 2026 GMT
  host: slidev-mcp.org
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slidev MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slidev MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Slidev MCP
provider_slug: slidev-mcp-org
slug: slidev-mcp-org-domain-security
source_filename: slidev-mcp-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slidev-mcp.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 09:57:21 2026 GMT\n  hsts: false\ndomains:\n- domain: slidev-mcp.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slidev-mcp-org/security/slidev-mcp-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Presentation
- Slidev
- LLM
- Low-Code
---
