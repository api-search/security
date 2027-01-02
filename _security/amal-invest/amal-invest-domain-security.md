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
  domain: amalinvest.com
  spf: true
hosts:
- cert_expires: Feb 25 06:26:46 2027 GMT
  host: amalinvest.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Amal Invest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amal Invest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Amal Invest
provider_slug: amal-invest
slug: amal-invest-domain-security
source_filename: amal-invest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amalinvest.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:26:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: amalinvest.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amal-invest/security/amal-invest-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Investing
- Islamic Finance
- Halal Investing
- Shariah Compliance
- Wealth Management
---
