---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: paxai.app
  spf: false
hosts:
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: paxai.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Commonflame Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commonflame, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Commonflame
provider_slug: paxai-app
slug: paxai-app-domain-security
source_filename: paxai-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paxai.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: paxai.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/paxai-app/security/paxai-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Collaboration
- Open Source
- Workspace
- AI Agents
- Self-Hosted
---
