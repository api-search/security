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
  dnssec: true
  dnssec_validated: true
  domain: pasqal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
hosts:
- cert_expires: Feb 26 21:39:36 2027 GMT
  host: pasqal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 21:39:36 2027 GMT
  host: www.pasqal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 12:49:33 2027 GMT
  host: docs.pasqal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pasqal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pasqal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Pasqal
provider_slug: pasqal
slug: pasqal-domain-security
source_filename: pasqal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pasqal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:39:36 2027 GMT\n  hsts: false\n- host: www.pasqal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:39:36 2027 GMT\n  hsts: false\n- host: docs.pasqal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:49:33 2027 GMT\n  hsts: false\ndomains:\n- domain: pasqal.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pasqal/security/pasqal-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Quantum Computing
- Neutral Atom
- Quantum
- QPU
- Rydberg
- Pulse-Level Control
- Analog Quantum
- Digital Quantum
- HPC
- Optimization
- Quantum Machine Learning
- Quantum Simulation
- France
---
