---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shareseer.com
  spf: true
hosts:
- cert_expires: Jan  4 07:52:51 2027 GMT
  host: shareseer.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShareSEER Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShareSEER, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ShareSEER
provider_slug: shareseer-com
slug: shareseer-com-domain-security
source_filename: shareseer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shareseer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 07:52:51 2027 GMT\n  hsts: null\ndomains:\n- domain: shareseer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shareseer-com/security/shareseer-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Data
- SEC
- Insider Trading
---
