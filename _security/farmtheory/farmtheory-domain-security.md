---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: farmtheory.in
  spf: false
hosts:
- cert_expires: Mar  8 11:31:47 2027 GMT
  host: farmtheory.in
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Farmtheory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmtheory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Farmtheory
provider_slug: farmtheory
slug: farmtheory-domain-security
source_filename: farmtheory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farmtheory.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:31:47 2027 GMT\n  hsts: false\ndomains:\n- domain: farmtheory.in\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmtheory/security/farmtheory-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Agriculture
- Food Supply Chain
- Produce
- Restaurants
- Food Waste
- India
---
