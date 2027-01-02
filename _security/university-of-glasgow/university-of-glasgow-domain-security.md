---
api_specs:
- filename: university-of-glasgow-repository-api-openapi.yml
  format: yaml
  label: University of Glasgow Repository API
  slug: university-of-glasgow-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-glasgow/openapi/university-of-glasgow-repository-api-openapi.yml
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
  domain: gla.ac.uk
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  8 00:32:14 2027 GMT
  host: www.gla.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 10:33:52 2027 GMT
  host: eprints.gla.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 00:48:54 2027 GMT
  host: researchdata.gla.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Glasgow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Glasgow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Glasgow
provider_slug: university-of-glasgow
slug: university-of-glasgow-domain-security
source_filename: university-of-glasgow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gla.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:32:14 2027 GMT\n  hsts: false\n- host: eprints.gla.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 10:33:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: researchdata.gla.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 00:48:54 2027 GMT\n  hsts: false\ndomains:\n- domain: gla.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/university-of-glasgow/security/university-of-glasgow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Scotland
- Russell Group
- Research Data
- Repository
- OAI-PMH
- Open Access
- Identity Federation
- Digital Library
---
