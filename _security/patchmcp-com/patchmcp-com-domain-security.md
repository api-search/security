---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: patchmcp.com
  spf: true
hosts:
- cert_expires: Feb 14 16:15:38 2027 GMT
  host: patchmcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patch MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patch MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Patch MCP
provider_slug: patchmcp-com
slug: patchmcp-com-domain-security
source_filename: patchmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patchmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:15:38 2027 GMT\n  hsts: false\ndomains:\n- domain: patchmcp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/patchmcp-com/security/patchmcp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Telephony
- Automation
- Business
- Software-as-a-Service
---
