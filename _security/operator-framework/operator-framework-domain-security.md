---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: operatorframework.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 14 00:40:36 2027 GMT
  host: operatorframework.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 00:40:36 2027 GMT
  host: olm.operatorframework.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 00:40:36 2027 GMT
  host: sdk.operatorframework.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Operator Framework Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Operator Framework, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Operator Framework
provider_slug: operator-framework
slug: operator-framework-domain-security
source_filename: operator-framework-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: operatorframework.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 00:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: olm.operatorframework.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 00:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sdk.operatorframework.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 00:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: operatorframework.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/operator-framework/security/operator-framework-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automation
- Cloud-Native
- Incubating
- Kubernetes
- Lifecycle Management
- Operator
---
