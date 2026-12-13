---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: somvia.app
  spf: true
hosts:
- cert_expires: Jan 27 13:32:12 2027 GMT
  host: somvia.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Somvia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Somvia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Somvia
provider_slug: somvia-app
slug: somvia-app-domain-security
source_filename: somvia-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: somvia.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:32:12 2027 GMT\n  hsts: false\ndomains:\n- domain: somvia.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/somvia-app/security/somvia-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Health
- Fitness
- Apple Health
- Artificial Intelligence
---
