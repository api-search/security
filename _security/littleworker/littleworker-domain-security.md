---
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: littleworker.fr
  spf: true
hosts:
- cert_expires: Mar  5 11:52:38 2027 GMT
  host: www.littleworker.fr
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Littleworker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Littleworker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Littleworker
provider_slug: littleworker
slug: littleworker-domain-security
source_filename: littleworker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.littleworker.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 11:52:38 2027 GMT\n  hsts: false\ndomains:\n- domain: littleworker.fr\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/littleworker/security/littleworker-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Renovation
- Interior Design
- France
- Construction
---
