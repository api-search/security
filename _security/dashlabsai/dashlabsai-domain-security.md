---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: true
  domain: dashlabs.ai
  spf: true
hosts:
- cert_expires: Jan 23 03:54:03 2027 GMT
  host: dashlabs.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dashlabs.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dashlabs.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dashlabs.ai
provider_slug: dashlabsai
slug: dashlabsai-domain-security
source_filename: dashlabsai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dashlabs.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:54:03 2027 GMT\n  hsts: false\ndomains:\n- domain: dashlabs.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dashlabsai/security/dashlabsai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Laboratory Information System
- Clinic Management
- Electronic Health Records
- Medical Billing
- Software-as-a-Service
---
