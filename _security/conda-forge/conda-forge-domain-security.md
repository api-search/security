---
api_specs:
- filename: docs
  format: yaml
  label: Anaconda.org Package API
  slug: anacondaorg-package-api
  spec_type: OpenAPI
  url: https://api.anaconda.org/docs
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anaconda.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 01:22:41 2027 GMT
  host: anaconda.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 21:06:34 2027 GMT
  host: api.anaconda.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 21:06:34 2027 GMT
  host: conda.anaconda.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: conda-forge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for conda-forge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: conda-forge
provider_slug: conda-forge
slug: conda-forge-domain-security
source_filename: conda-forge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anaconda.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:22:41 2027 GMT\n  hsts: null\n- host: api.anaconda.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:06:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: conda.anaconda.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:06:34 2027 GMT\n  hsts: null\ndomains:\n- domain: anaconda.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conda-forge/security/conda-forge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Conda
- Packages
- Scientific Computing
- Python
- Open Source
---
