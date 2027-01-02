---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: andsonbiotech.com
  spf: true
hosts:
- cert_expires: Jan 30 17:19:49 2027 GMT
  host: www.andsonbiotech.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Andson Biotech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Andson Biotech, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Andson Biotech
provider_slug: andson-biotech
slug: andson-biotech-domain-security
source_filename: andson-biotech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.andsonbiotech.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:19:49 2027 GMT\n  hsts: false\ndomains:\n- domain: andsonbiotech.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/andson-biotech/security/andson-biotech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biotechnology
- Mass Spectrometry
- Microfluidics
- Sample Preparation
- Biotherapeutics
- Life Sciences
---
