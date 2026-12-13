---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uxus.finance
  spf: true
hosts:
- cert_expires: Jan 29 19:37:33 2027 GMT
  host: uxus.finance
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: uxus-finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for uxus-finance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: uxus-finance
provider_slug: uxus-finance
slug: uxus-finance-domain-security
source_filename: uxus-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uxus.finance\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:37:33 2027 GMT\n  hsts: null\ndomains:\n- domain: uxus.finance\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uxus-finance/security/uxus-finance-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
