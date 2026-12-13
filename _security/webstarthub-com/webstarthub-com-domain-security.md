---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: webstarthub.com
  spf: false
hosts:
- cert_expires: Jan 28 05:42:28 2027 GMT
  host: webstarthub.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WebStartHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebStartHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WebStartHub
provider_slug: webstarthub-com
slug: webstarthub-com-domain-security
source_filename: webstarthub-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webstarthub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:42:28 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: webstarthub.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webstarthub-com/security/webstarthub-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Web Design
- Hosting
- Software-as-a-Service
- German Market
---
