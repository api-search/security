---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: KIT Library Catalogue REST API (self-hosted Koha)
  slug: library-catalog-api
  spec_type: OpenAPI
  url: https://katalog.bibliothek.kit.edu/api/v1/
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
  domain: kit.edu
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 23:06:13 2027 GMT
  host: www.kit.edu
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 22:30:30 2027 GMT
  host: www.bibliothek.kit.edu
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 00:34:16 2027 GMT
  host: dbkit.bibliothek.kit.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Karlsruhe Institute of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Karlsruhe Institute of Technology, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Karlsruhe Institute of Technology
provider_slug: karlsruhe-institute-of-technology
slug: karlsruhe-institute-of-technology-domain-security
source_filename: karlsruhe-institute-of-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kit.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:06:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: www.bibliothek.kit.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: dbkit.bibliothek.kit.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:34:16 2027 GMT\n  hsts: false\ndomains:\n- domain: kit.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/karlsruhe-institute-of-technology/security/karlsruhe-institute-of-technology-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Technical University
- Germany
- Europe
- Research
- Research Data
- Open Access
- Open Science
- Institutional Repository
- Library
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Computing
- TU9
- Helmholtz Association
---
