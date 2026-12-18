---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gen1e.com
  spf: false
hosts:
- cert_expires: Jan 29 06:37:12 2027 GMT
  host: www.gen1e.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GEn1E Lifesciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GEn1E Lifesciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: GEn1E Lifesciences
provider_slug: gen1e-lifesciences
slug: gen1e-lifesciences-domain-security
source_filename: gen1e-lifesciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gen1e.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 06:37:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gen1e.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gen1e-lifesciences/security/gen1e-lifesciences-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biotechnology
- Life Sciences
- Drug Development
- Clinical Trials
- Rare Diseases
- Artificial Intelligence
---
