---
description: ''
domains:
- bimi: false
  caa:
  - meiguo.ytaotao.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bioyi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: bioyi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bioyi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bioyi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Bioyi
provider_slug: bioyi
slug: bioyi-domain-security
source_filename: bioyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bioyi.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: bioyi.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - meiguo.ytaotao.net.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bioyi/security/bioyi-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
