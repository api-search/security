---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: junocapital.com.cn
  spf: false
hosts:
- host: junocapital.com.cn
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''junocapital'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 金诺碳投 (JUNO) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 金诺碳投 (JUNO), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 金诺碳投 (JUNO)
provider_slug: junocapital-com
slug: junocapital-com-domain-security
source_filename: junocapital-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: junocapital.com.cn\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''junocapital'\n  hsts: null\ndomains:\n- domain: junocapital.com.cn\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/junocapital-com/security/junocapital-com-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Carbon
- Sustainability
- Consulting
- Climate
- China
---
