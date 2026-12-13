---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: infinitypharma.com
  spf: true
hosts:
- cert_expires: Jan 18 22:02:52 2027 GMT
  host: www.infinitypharma.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infinity Pharmaceuticals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infinity Pharmaceuticals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Infinity Pharmaceuticals
provider_slug: infinity-pharmaceuticals
slug: infinity-pharmaceuticals-domain-security
source_filename: infinity-pharmaceuticals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infinitypharma.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:02:52 2027 GMT\n  hsts: false\ndomains:\n- domain: infinitypharma.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infinity-pharmaceuticals/security/infinity-pharmaceuticals-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Biotechnology
- Hormone Therapy
- Genomics
- Patient Care
---
