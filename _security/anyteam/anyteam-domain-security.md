---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: anyteam.com
  spf: true
hosts:
- cert_expires: Mar  8 20:22:14 2027 GMT
  host: www.anyteam.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AnyTeam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AnyTeam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AnyTeam
provider_slug: anyteam
slug: anyteam-domain-security
source_filename: anyteam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anyteam.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:22:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: anyteam.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anyteam/security/anyteam-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Sales
- Revenue Operations
- AI Agents
- CRM
- Sales Enablement
- Forecasting
---
