---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lyell.com
  spf: true
hosts:
- cert_expires: Jan 28 23:06:28 2027 GMT
  host: lyell.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lyell Immunopharma, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lyell Immunopharma, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lyell Immunopharma, Inc.
provider_slug: lyell
slug: lyell-domain-security
source_filename: lyell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lyell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:06:28 2027 GMT\n  hsts: false\ndomains:\n- domain: lyell.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lyell/security/lyell-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cell Therapy
- CAR T‑Cell
- Oncology
- Clinical Trials
- Manufacturing
---
