---
description: ''
domains:
- bimi: false
  caa:
  - apifox.com.w.kunlunpi.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apifox.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Dec 30 23:59:59 2026 GMT
  host: apifox.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apifox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apifox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apifox
provider_slug: apifox
slug: apifox-domain-security
source_filename: apifox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apifox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: apifox.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - apifox.com.w.kunlunpi.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apifox/security/apifox-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Mock
- CI/CD
---
