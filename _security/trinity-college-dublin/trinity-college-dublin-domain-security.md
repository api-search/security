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
  domain: tcd.ie
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:domains@microsoft.com"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoftonline.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 20:04:27 2027 GMT
  host: www.tcd.ie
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
- cert_expires: Feb  6 20:04:27 2027 GMT
  host: idp.tcd.ie
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 06:40:39 2027 GMT
  host: login.microsoftonline.com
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
name: Trinity College Dublin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trinity College Dublin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Trinity College Dublin
provider_slug: trinity-college-dublin
slug: trinity-college-dublin-domain-security
source_filename: trinity-college-dublin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tcd.ie\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:04:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.tcd.ie\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:04:27 2027 GMT\n  hsts: false\n- host: login.microsoftonline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 06:40:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tcd.ie\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: microsoftonline.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:domains@microsoft.com\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trinity-college-dublin/security/trinity-college-dublin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Ireland
- Research Repository
- Identity Federation
- Library
- Open Access
- Digital Collections
- IIIF
- OAI-PMH
- Shibboleth
- DataCite
- Legal Deposit
---
