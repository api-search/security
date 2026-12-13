---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - h2
      - h3
      target: skinwinking.com
    published: true
  dnssec: true
  domain: skinwinking.com
  spf: true
hosts:
- cert_expires: Feb  9 07:16:37 2027 GMT
  host: skinwinking.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: skinwinking-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for skinwinking-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: skinwinking-com
provider_slug: skinwinking-com
slug: skinwinking-com-domain-security
source_filename: skinwinking-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skinwinking.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:16:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skinwinking.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: skinwinking.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/skinwinking-com/security/skinwinking-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
