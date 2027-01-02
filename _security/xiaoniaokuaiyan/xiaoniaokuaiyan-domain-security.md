---
description: ''
domains:
- bimi: false
  caa:
  - www.xiaoniao99.com.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xiaoniaokuaiyan.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: xiaoniaokuaiyan.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''xiaoniaokua'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: xiaoniaokuaiyan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xiaoniaokuaiyan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: xiaoniaokuaiyan
provider_slug: xiaoniaokuaiyan
slug: xiaoniaokuaiyan-domain-security
source_filename: xiaoniaokuaiyan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xiaoniaokuaiyan.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''xiaoniaokua'\n  hsts: null\ndomains:\n- domain: xiaoniaokuaiyan.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - www.xiaoniao99.com.\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xiaoniaokuaiyan/security/xiaoniaokuaiyan-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- Healthcare
- Health
- Medical Testing
- Diagnostics
- Home Care
- China
- Internet Hospital
---
