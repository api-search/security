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
  domain: ankr.us
  spf: true
hosts:
- cert_expires: Jan 20 08:02:10 2027 GMT
  host: ankr.us
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ankr Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ankr Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Ankr Health
provider_slug: ankr-health
slug: ankr-health-domain-security
source_filename: ankr-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ankr.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 08:02:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ankr.us\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ankr-health/security/ankr-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Artificial Intelligence
- AI Agents
- Medical Practices
- EHR Integration
- Patient Engagement
- Oncology
---
