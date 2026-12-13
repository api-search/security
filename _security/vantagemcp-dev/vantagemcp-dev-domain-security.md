---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vantagemcp.dev
  spf: true
hosts:
- cert_expires: Jan 10 03:28:21 2027 GMT
  host: vantagemcp.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vantage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vantage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vantage
provider_slug: vantagemcp-dev
slug: vantagemcp-dev-domain-security
source_filename: vantagemcp-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vantagemcp.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 03:28:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vantagemcp.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vantagemcp-dev/security/vantagemcp-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Visibility
- MCP
- Branding
---
