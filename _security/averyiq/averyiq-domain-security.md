---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: averyiq.com
  spf: true
hosts:
- cert_expires: Feb 25 04:04:23 2027 GMT
  host: averyiq.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AveryIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AveryIQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AveryIQ
provider_slug: averyiq
slug: averyiq-domain-security
source_filename: averyiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: averyiq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:04:23 2027 GMT\n  hsts: false\ndomains:\n- domain: averyiq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/averyiq/security/averyiq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- CRM
- Artificial Intelligence
- AI Assistant
- Lead Generation
- Sales Follow-Up
- Y Combinator
---
