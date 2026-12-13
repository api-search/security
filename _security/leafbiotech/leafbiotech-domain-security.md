---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: leafbiotech.com
  spf: false
hosts:
- cert_expires: Mar  1 22:27:45 2027 GMT
  host: www.leafbiotech.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Leafbiotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Leafbiotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Leafbiotech
provider_slug: leafbiotech
slug: leafbiotech-domain-security
source_filename: leafbiotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leafbiotech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:27:45 2027 GMT\n  hsts: false\ndomains:\n- domain: leafbiotech.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leafbiotech/security/leafbiotech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- plant‑based materials
- Sustainable Packaging
- bio‑based fibers
- FDCA
- Biotechnology
---
