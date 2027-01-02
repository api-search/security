---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "cloudflare.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ub.edu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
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
  domain: edugain.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 10 05:43:56 2027 GMT
  host: www.ub.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  8 10:02:33 2027 GMT
  host: technical.edugain.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 12:23:46 2027 GMT
  host: www.rediris.es
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Barcelona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Barcelona, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Barcelona
provider_slug: university-of-barcelona
slug: university-of-barcelona-domain-security
source_filename: university-of-barcelona-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ub.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 10 05:43:56 2027 GMT\n  hsts: null\n- host: technical.edugain.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:02:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.rediris.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:23:46 2027 GMT\n  hsts: false\ndomains:\n- domain: ub.edu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n\
  \  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: edugain.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-barcelona/security/university-of-barcelona-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Spain
- Catalonia
- Identity Federation
- SAML
- Shibboleth
- eduGAIN
- LTI
- LMS
- OAI-PMH
- Repository
- DSpace
- Research Data
- Library
- Scholarly
- Crossref
- Open Access
---
