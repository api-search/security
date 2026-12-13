---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: enrichifydata.com
  spf: false
hosts:
- cert_expires: Jan 28 11:05:27 2027 GMT
  host: www.enrichifydata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enrichify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enrichify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Enrichify
provider_slug: enrichify-data
slug: enrichify-data-domain-security
source_filename: enrichify-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enrichifydata.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:05:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: enrichifydata.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enrichify-data/security/enrichify-data-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Predictive Analytics
- Marketing
- Consumer Insights
---
