---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-08'
    index:
    - alpn:
      - h2
      target: facesearch.net
    published: true
  dnssec: true
  domain: facesearch.net
  spf: true
hosts:
- cert_expires: Jan 31 09:35:21 2027 GMT
  host: facesearch.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FaceSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FaceSearch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FaceSearch
provider_slug: facesearch-net
slug: facesearch-net-domain-security
source_filename: facesearch-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: facesearch.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:35:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: facesearch.net\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: true\n    index:\n    - target: facesearch.net\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/facesearch-net/security/facesearch-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Reverse-Search
- Facial Recognition
- Privacy
---
