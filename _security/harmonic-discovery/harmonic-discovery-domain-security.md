---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: harmonicdiscovery.com
  spf: true
hosts:
- cert_expires: Jan 21 15:17:48 2027 GMT
  host: harmonicdiscovery.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Harmonic Discovery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harmonic Discovery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Harmonic Discovery
provider_slug: harmonic-discovery
slug: harmonic-discovery-domain-security
source_filename: harmonic-discovery-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: harmonicdiscovery.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 15:17:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: harmonicdiscovery.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harmonic-discovery/security/harmonic-discovery-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Drug Discovery
- Machine Learning
- Biotechnology
- Pharmaceuticals
- Generative Chemistry
- Precision Pharmacology
---
