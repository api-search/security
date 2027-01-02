---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: hokudai.ac.jp
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 30 10:12:21 2027 GMT
  host: www.hokudai.ac.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 05:09:23 2027 GMT
  host: www.iic.hokudai.ac.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 05:20:10 2027 GMT
  host: aidipigakunin2.oicte.hokudai.ac.jp
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hokkaido University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hokkaido University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hokkaido University
provider_slug: hokkaido
slug: hokkaido-domain-security
source_filename: hokkaido-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hokudai.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 10:12:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.iic.hokudai.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 05:09:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aidipigakunin2.oicte.hokudai.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 05:20:10 2027 GMT\n  hsts: null\ndomains:\n- domain: hokudai.ac.jp\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hokkaido/security/hokkaido-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Japan
- National University
- Research
- Open Access
- Institutional Repository
- Identity Federation
- Shibboleth
- Research Computing
- Course Catalog
- Persistent Identifiers
---
