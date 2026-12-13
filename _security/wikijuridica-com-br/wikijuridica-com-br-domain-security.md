---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - mcp
      - h2
      target: wikijuridica.com.br
    published: true
  dnssec: true
  domain: wikijuridica.com.br
  spf: true
hosts:
- cert_expires: Jan  4 06:46:32 2027 GMT
  host: wikijuridica.com.br
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: wikijuridica-com-br Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for wikijuridica-com-br, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: wikijuridica-com-br
provider_slug: wikijuridica-com-br
slug: wikijuridica-com-br-domain-security
source_filename: wikijuridica-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wikijuridica.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 06:46:32 2027 GMT\n  hsts: null\ndomains:\n- domain: wikijuridica.com.br\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: wikijuridica.com.br\n      alpn:\n      - mcp\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wikijuridica-com-br/security/wikijuridica-com-br-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
