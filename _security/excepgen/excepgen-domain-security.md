---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: excepgen.com
  spf: true
hosts:
- cert_expires: Mar  9 03:34:36 2027 GMT
  host: www.excepgen.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ExcepGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ExcepGen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ExcepGen
provider_slug: excepgen
slug: excepgen-domain-security
source_filename: excepgen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.excepgen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 03:34:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: excepgen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/excepgen/security/excepgen-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biotechnology
- mRNA
- Vaccines
- Therapeutics
- Life Sciences
---
