---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: cmegroup.com
  spf: true
hosts:
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: www.cmegroup.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: dataservices.cmegroup.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 00:12:01 2027 GMT
  host: refdata.api.cmegroup.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CME Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CME Group, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CME Group
provider_slug: cme-group
slug: cme-group-domain-security
source_filename: cme-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cmegroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: null\n- host: dataservices.cmegroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: refdata.api.cmegroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:12:01 2027 GMT\n  hsts: null\ndomains:\n- domain: cmegroup.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cme-group/security/cme-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Capital Markets
- Derivatives
- Exchange
- Financial Markets
- Futures
- Market Data
- Options
- Reference Data
- Trading
- Fortune 1000
---
