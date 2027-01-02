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
  domain: aligos.com
  spf: true
hosts:
- cert_expires: Feb  9 13:01:25 2027 GMT
  host: aligos.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aligos Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aligos Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aligos Therapeutics
provider_slug: aligos-therapeutics-nas-algs
slug: aligos-therapeutics-nas-algs-domain-security
source_filename: aligos-therapeutics-nas-algs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aligos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:01:25 2027 GMT\n  hsts: false\ndomains:\n- domain: aligos.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aligos-therapeutics-nas-algs/security/aligos-therapeutics-nas-algs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Antiviral Therapeutics
- Hepatitis B
- MASH
- Clinical Stage
- Life Sciences
---
