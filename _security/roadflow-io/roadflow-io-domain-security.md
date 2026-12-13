---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roadflow.io
  spf: true
hosts:
- cert_expires: Feb  8 23:16:50 2027 GMT
  host: roadflow.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: roadflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for roadflow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: roadflow
provider_slug: roadflow-io
slug: roadflow-io-domain-security
source_filename: roadflow-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roadflow.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:16:50 2027 GMT\n  hsts: false\ndomains:\n- domain: roadflow.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roadflow-io/security/roadflow-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Roadmaps
- Product Management
- Collaboration
- Slack Integration
---
