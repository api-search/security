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
  domain: st-andrews.ac.uk
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 00:16:05 2027 GMT
  host: www.st-andrews.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 03:28:27 2027 GMT
  host: research-repository.st-andrews.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 11 23:39:08 2027 GMT
  host: login.st-andrews.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of St Andrews Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of St Andrews, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of St Andrews
provider_slug: university-of-st-andrews
slug: university-of-st-andrews-domain-security
source_filename: university-of-st-andrews-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.st-andrews.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 00:16:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: research-repository.st-andrews.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 03:28:27 2027 GMT\n  hsts: false\n- host: login.st-andrews.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:39:08 2027 GMT\n  hsts: null\ndomains:\n- domain: st-andrews.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/university-of-st-andrews/security/university-of-st-andrews-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Public Research University
- United Kingdom
- Scotland
- Research
- Research Repository
- Open Access
- OAI-PMH
- Identity Federation
- Shibboleth
- Persistent Identifiers
---
