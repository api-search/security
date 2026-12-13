---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:coramil@happyfresh.com"
  dmarc: true
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: happyfresh.id
  spf: true
hosts:
- cert_expires: Jun 17 09:37:18 2027 GMT
  host: www.happyfresh.id
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Happyfresh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Happyfresh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Happyfresh
provider_slug: happyfresh
slug: happyfresh-domain-security
source_filename: happyfresh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.happyfresh.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 09:37:18 2027 GMT\n  hsts: false\ndomains:\n- domain: happyfresh.id\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:coramil@happyfresh.com\"\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/happyfresh/security/happyfresh-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Grocery
- E-Commerce
- Delivery
- Southeast Asia
---
