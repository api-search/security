---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      target: www.praegant.net
    published: true
  dnssec: true
  domain: praegant.net
  spf: true
hosts:
- cert_expires: Feb  3 05:12:51 2027 GMT
  host: praegant.net
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Landhaus Apartments Prägant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landhaus Apartments Prägant, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Landhaus Apartments Prägant
provider_slug: praegant-net
slug: praegant-net-domain-security
source_filename: praegant-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: praegant.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:12:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: praegant.net\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: www.praegant.net\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/praegant-net/security/praegant-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hospitality
- Vacation Rentals
- Austria
- Bad Kleinkirchheim
- Family Business
---
