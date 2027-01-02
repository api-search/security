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
  domain: uaeu.ac.ae
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.uaeu.ac.ae
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: eisprod.uaeu.ac.ae
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 21 19:47:19 2027 GMT
  host: scholarworks.uaeu.ac.ae
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: United Arab Emirates University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for United Arab Emirates University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: United Arab Emirates University
provider_slug: united-arab-emirates-university
slug: united-arab-emirates-university-domain-security
source_filename: united-arab-emirates-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uaeu.ac.ae\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: eisprod.uaeu.ac.ae\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: null\n- host: scholarworks.uaeu.ac.ae\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 19:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uaeu.ac.ae\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/united-arab-emirates-university/security/united-arab-emirates-university-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Arab Emirates
- Middle East
- Public Research University
- Identity Federation
- Research Repository
- Open Data
- OAI-PMH
- SCIM
- SAML
---
