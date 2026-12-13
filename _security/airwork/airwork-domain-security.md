---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: airworkhq.com
  spf: true
hosts:
- cert_expires: Apr 22 15:51:35 2027 GMT
  host: www.airworkhq.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Airwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airwork, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Airwork
provider_slug: airwork
slug: airwork-domain-security
source_filename: airwork-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.airworkhq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 15:51:35 2027 GMT\n  hsts: false\ndomains:\n- domain: airworkhq.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airwork/security/airwork-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Staffing
- On-Demand
- Workforce
- Y Combinator
- Canada
---
