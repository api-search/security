---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: dazngroup.com
  spf: false
hosts:
- cert_expires: Mar  7 04:21:39 2027 GMT
  host: dazngroup.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DAZN Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DAZN Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: DAZN Group
provider_slug: dazngroup-com
slug: dazngroup-com-domain-security
source_filename: dazngroup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dazngroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 04:21:39 2027 GMT\n  hsts: false\ndomains:\n- domain: dazngroup.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dazngroup-com/security/dazngroup-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Sports
- Streaming
- Entertainment
- Video
- Subscription
---
