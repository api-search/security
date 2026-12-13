---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: posylai.ru
  spf: false
hosts:
- cert_expires: Jan 28 22:20:06 2027 GMT
  host: posylai.ru
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PosylAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PosylAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PosylAI
provider_slug: posylai-ru
slug: posylai-ru-domain-security
source_filename: posylai-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: posylai.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:20:06 2027 GMT\n  hsts: false\ndomains:\n- domain: posylai.ru\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/posylai-ru/security/posylai-ru-domain-security.yml
summary_line: TLSv1.3
tags:
- Email Marketing
- AI Agents
- Automation
- Russian
- Software-as-a-Service
---
