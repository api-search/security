---
description: ''
domains:
- bimi: false
  caa:
  - bangyao6689.websitecname.cn.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bangyaobio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.bangyaobio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''www.bangyao'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bangyaobiological Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bangyaobiological, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Bangyaobiological
provider_slug: bangyaobiological
slug: bangyaobiological-domain-security
source_filename: bangyaobiological-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bangyaobio.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''www.bangyao'\n  hsts: null\ndomains:\n- domain: bangyaobio.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - bangyao6689.websitecname.cn.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bangyaobiological/security/bangyaobiological-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Biotechnology
- Medical Devices
- Polymers
- Manufacturing
- China
---
