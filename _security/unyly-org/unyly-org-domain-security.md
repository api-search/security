---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: unyly.org
  spf: true
hosts:
- cert_expires: Jan  8 04:23:09 2027 GMT
  host: unyly.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unyly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unyly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unyly
provider_slug: unyly-org
slug: unyly-org-domain-security
source_filename: unyly-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unyly.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 04:23:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: unyly.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unyly-org/security/unyly-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Catalog
- Marketplace
- AI Tools
- MCP
- Gateways
- Deploy
---
