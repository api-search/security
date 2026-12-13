---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-27'
    index:
    - alpn:
      - h2
      target: www.trend.az
    published: true
  dnssec: true
  domain: trend.az
  spf: true
hosts:
- cert_expires: Feb  2 04:17:34 2027 GMT
  host: trend.az
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trend News Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trend News Agency, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Trend News Agency
provider_slug: trend-az
slug: trend-az-domain-security
source_filename: trend-az-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trend.az\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:17:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trend.az\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: true\n    index:\n    - target: www.trend.az\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/trend-az/security/trend-az-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- News
- Media
- Azerbaijan
- Central Asia
---
