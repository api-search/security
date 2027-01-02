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
  domain: arrikto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  8 18:25:31 2027 GMT
  host: www.arrikto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 02:29:52 2027 GMT
  host: academy.arrikto.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Arrikto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arrikto, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Arrikto
provider_slug: arrikto
slug: arrikto-domain-security
source_filename: arrikto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arrikto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:25:31 2027 GMT\n  hsts: false\n- host: academy.arrikto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 02:29:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: arrikto.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arrikto/security/arrikto-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- MLOps
- Kubernetes
- Artificial Intelligence
- Data Management
---
