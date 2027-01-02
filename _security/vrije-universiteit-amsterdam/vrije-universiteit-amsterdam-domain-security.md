---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issuewild ";"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:socc@vu.nl"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: vu.nl
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 04:57:44 2027 GMT
  host: vu.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 17:29:22 2027 GMT
  host: research.vu.nl
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 10:47:58 2027 GMT
  host: stsfed.login.vu.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vrije Universiteit Amsterdam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vrije Universiteit Amsterdam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Vrije Universiteit Amsterdam
provider_slug: vrije-universiteit-amsterdam
slug: vrije-universiteit-amsterdam-domain-security
source_filename: vrije-universiteit-amsterdam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vu.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:57:44 2027 GMT\n  hsts: null\n- host: research.vu.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:29:22 2027 GMT\n  hsts: null\n- host: stsfed.login.vu.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 10:47:58 2027 GMT\n  hsts: null\ndomains:\n- domain: vu.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:socc@vu.nl\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n\
  \  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vrije-universiteit-amsterdam/security/vrije-universiteit-amsterdam-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Netherlands
- Europe
- Research
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
- Open Access
- Public Research University
---
