---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: neofusion.cn
  spf: false
hosts:
- host: neofusion.cn
  hsts: null
  https: true
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''neofusion.c'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neofusion Anhui Energy Technology Co Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neofusion Anhui Energy Technology Co Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Neofusion Anhui Energy Technology Co Ltd
provider_slug: neofusion-anhui-energy-technology-co-ltd
slug: neofusion-anhui-energy-technology-co-ltd-domain-security
source_filename: neofusion-anhui-energy-technology-co-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neofusion.cn\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''neofusion.c'\n  hsts: null\ndomains:\n- domain: neofusion.cn\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neofusion-anhui-energy-technology-co-ltd/security/neofusion-anhui-energy-technology-co-ltd-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
