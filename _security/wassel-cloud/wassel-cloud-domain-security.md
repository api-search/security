---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wassel.cloud
  spf: true
hosts:
- cert_expires: Feb 19 16:04:49 2027 GMT
  host: wassel.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: wassel-cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wassel-cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: wassel-cloud
provider_slug: wassel-cloud
slug: wassel-cloud-domain-security
source_filename: wassel-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wassel.cloud\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:04:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wassel.cloud\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wassel-cloud/security/wassel-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- MCP
- Integration
- MENA
- Artificial Intelligence
- Automation
---
