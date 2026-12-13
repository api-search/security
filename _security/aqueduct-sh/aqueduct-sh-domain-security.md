---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: aqueduct.sh
  spf: true
hosts:
- cert_expires: Feb 18 22:12:57 2027 GMT
  host: aqueduct.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aqueduct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aqueduct, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aqueduct
provider_slug: aqueduct-sh
slug: aqueduct-sh-domain-security
source_filename: aqueduct-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aqueduct.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:12:57 2027 GMT\n  hsts: false\ndomains:\n- domain: aqueduct.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aqueduct-sh/security/aqueduct-sh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Procedural Textures
- Materials
- 3D Graphics
- Game Development
- MCP
- Shaders
- Unreal Engine
---
