---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: servis.ai
  spf: true
hosts:
- cert_expires: Feb  7 17:50:34 2027 GMT
  host: servis.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FreeAgent CRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreeAgent CRM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FreeAgent CRM
provider_slug: freeagent-crm
slug: freeagent-crm-domain-security
source_filename: freeagent-crm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: servis.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:50:34 2027 GMT\n  hsts: false\ndomains:\n- domain: servis.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freeagent-crm/security/freeagent-crm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CRM
- Software-as-a-Service
- Sales
- Marketing
- Automation
- Small Business
---
