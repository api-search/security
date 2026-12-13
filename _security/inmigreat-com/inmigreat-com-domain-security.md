---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: inmigreat.com
  spf: true
hosts:
- cert_expires: May 29 07:44:36 2027 GMT
  host: inmigreat.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inmigreat Public Data API & MCP server Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inmigreat Public Data API & MCP server, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Inmigreat Public Data API & MCP server
provider_slug: inmigreat-com
slug: inmigreat-com-domain-security
source_filename: inmigreat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inmigreat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 07:44:36 2027 GMT\n  hsts: false\ndomains:\n- domain: inmigreat.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inmigreat-com/security/inmigreat-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Immigration
- Data
- Public APIs
- Open Data
- CC-BY
---
