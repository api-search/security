---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: predmcp.com
  spf: true
hosts:
- cert_expires: Feb  2 09:24:37 2027 GMT
  host: predmcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PredMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PredMCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: PredMCP
provider_slug: predmcp-com
slug: predmcp-com-domain-security
source_filename: predmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: predmcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 09:24:37 2027 GMT\n  hsts: false\ndomains:\n- domain: predmcp.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predmcp-com/security/predmcp-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Market Data
- Artificial Intelligence
- Trading Agents
- Open Source
---
