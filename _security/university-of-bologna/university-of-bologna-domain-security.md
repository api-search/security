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
  domain: unibo.it
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jul  4 00:43:10 2027 GMT
  host: www.unibo.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jul  4 00:43:10 2027 GMT
  host: dati.unibo.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jul  4 00:43:10 2027 GMT
  host: amsacta.unibo.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Bologna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Bologna, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Bologna
provider_slug: university-of-bologna
slug: university-of-bologna-domain-security
source_filename: university-of-bologna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unibo.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  4 00:43:10 2027 GMT\n  hsts: false\n- host: dati.unibo.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  4 00:43:10 2027 GMT\n  hsts: false\n- host: amsacta.unibo.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  4 00:43:10 2027 GMT\n  hsts: false\ndomains:\n- domain: unibo.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-bologna/security/university-of-bologna-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Education
- Higher Education
- University
- Italy
- Europe
- Research
- Research Repository
- Open Data
- Open Access
- Library
- OAI-PMH
- Identity Federation
- Scholarly Publishing
- LMS
---
