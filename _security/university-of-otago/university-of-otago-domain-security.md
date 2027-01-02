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
  domain: otago.ac.nz
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - globalsign
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Mar 17 05:06:51 2027 GMT
  host: www.otago.ac.nz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 21:39:04 2027 GMT
  host: artificialintelligence.otago.ac.nz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 13:26:17 2027 GMT
  host: ourarchive.otago.ac.nz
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
name: University of Otago Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Otago, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Otago
provider_slug: university-of-otago
slug: university-of-otago-domain-security
source_filename: university-of-otago-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.otago.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:06:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: artificialintelligence.otago.ac.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:39:04 2027 GMT\n  hsts: false\n- host: ourarchive.otago.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 13:26:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: otago.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - globalsign\n  - google\n  - microsoft\n  - miro\n\
  \  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-otago/security/university-of-otago-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- New Zealand
- Research
- Research Repository
- Open Access
- Repository
- Identity Federation
- Shibboleth
- SAML
- OAI-PMH
- LMS
- DataCite
- Crossref
- Metadata
- Library
---
