---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: vates.tech
  spf: true
hosts:
- cert_expires: Jan 17 06:11:56 2027 GMT
  host: vates.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vates, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vates
provider_slug: vates
slug: vates-domain-security
source_filename: vates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vates.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 06:11:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vates.tech\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vates/security/vates-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Virtualization
- Hypervisor
- Infrastructure
- Backup
- Open Source
- DevOps
- MCP
---
