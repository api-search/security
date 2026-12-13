---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: perfumate.app
  spf: false
hosts:
- cert_expires: Dec 26 00:29:35 2026 GMT
  host: perfumate.app
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PerfuMate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PerfuMate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: PerfuMate
provider_slug: perfumate-app
slug: perfumate-app-domain-security
source_filename: perfumate-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perfumate.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 00:29:35 2026 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: perfumate.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perfumate-app/security/perfumate-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Perfume
- Software
- Formulation
- Artificial Intelligence
---
