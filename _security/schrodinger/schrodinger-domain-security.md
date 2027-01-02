---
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
  domain: schrodinger.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
  - webex
hosts:
- cert_expires: Jan 23 05:17:54 2027 GMT
  host: www.schrodinger.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 19:00:21 2027 GMT
  host: my.schrodinger.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Schrödinger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schrödinger, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Schrödinger
provider_slug: schrodinger
slug: schrodinger-domain-security
source_filename: schrodinger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.schrodinger.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 05:17:54 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: my.schrodinger.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:00:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schrodinger.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - webex\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schrodinger/security/schrodinger-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Drug Discovery
- Computational Chemistry
- Molecular Simulation
- Physics-Based Modeling
- Free Energy Perturbation
- Molecular Dynamics
- Quantum Chemistry
- Materials Science
- Biologics
- Cheminformatics
- AI for Science
- Life Sciences
- Pharmaceuticals
- Maestro
- Live Design
- PyMOL
- Python API
- KNIME
- Enterprise Software
- Public Company
---
