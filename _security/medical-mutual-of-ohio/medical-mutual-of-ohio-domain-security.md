---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medmutual.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 31 02:00:42 2027 GMT
  host: www.medmutual.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Medical Mutual of Ohio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Medical Mutual of Ohio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Medical Mutual of Ohio
provider_slug: medical-mutual-of-ohio
slug: medical-mutual-of-ohio-domain-security
source_filename: medical-mutual-of-ohio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.medmutual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:00:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: medmutual.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medical-mutual-of-ohio/security/medical-mutual-of-ohio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health Insurance
- Healthcare
- Insurance
- Ohio
---
