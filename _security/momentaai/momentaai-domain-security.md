---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: momenta.ai
  spf: true
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: momenta.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momentaai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momentaai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Momentaai
provider_slug: momentaai
slug: momentaai-domain-security
source_filename: momentaai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: momenta.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: momenta.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momentaai/security/momentaai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Autonomous Driving
- Artificial Intelligence
- Robotics
- Transportation
- Technology
---
