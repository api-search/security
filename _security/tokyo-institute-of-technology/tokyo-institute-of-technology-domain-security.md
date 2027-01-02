---
api_specs:
- filename: tokyo-institute-of-technology-oai-pmh-api-openapi.yml
  format: yaml
  label: Tokyo Institute of Technology OAI PMH API
  slug: tokyo-institute-of-technology-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokyo-institute-of-technology/openapi/tokyo-institute-of-technology-oai-pmh-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: isct.ac.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: titech.ac.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 18 07:38:08 2027 GMT
  host: www.isct.ac.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 23 07:28:17 2027 GMT
  host: www.titech.ac.jp
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 09:14:02 2027 GMT
  host: portal.titech.ac.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tokyo Institute of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tokyo Institute of Technology, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tokyo Institute of Technology
provider_slug: tokyo-institute-of-technology
slug: tokyo-institute-of-technology-domain-security
source_filename: tokyo-institute-of-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.isct.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 07:38:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.titech.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 07:28:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: portal.titech.ac.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 09:14:02 2027 GMT\n  hsts: false\ndomains:\n- domain: isct.ac.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ titech.ac.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokyo-institute-of-technology/security/tokyo-institute-of-technology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Institute of Technology
- Japan
- Research
- Research Data
- Open Access
- Institutional Repository
- OAI-PMH
- Identity Federation
- Shibboleth
- SAML
- Research Computing
- Course Catalog
- Library
---
