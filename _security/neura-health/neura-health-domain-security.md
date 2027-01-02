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
  domain: neurahealth.co
  spf: true
hosts:
- cert_expires: Jan 28 06:45:32 2027 GMT
  host: www.neurahealth.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neura Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neura Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neura Health
provider_slug: neura-health
slug: neura-health-domain-security
source_filename: neura-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.neurahealth.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:45:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: neurahealth.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neura-health/security/neura-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Telehealth
- Neurology
- Virtual Care
- Artificial Intelligence
---
