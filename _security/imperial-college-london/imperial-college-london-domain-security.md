---
api_specs:
- filename: imperial-college-london-core-api-openapi.yml
  format: yaml
  label: Spiral Open Access Repository (DSpace 7 REST API)
  slug: spiral-dspace-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperial-college-london/openapi/imperial-college-london-core-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: imperial.ac.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Jan 22 23:26:25 2027 GMT
  host: www.imperial.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 02:34:57 2027 GMT
  host: spiral.imperial.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 00:55:17 2027 GMT
  host: canvas.imperial.ac.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Imperial College London Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imperial College London, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Imperial College London
provider_slug: imperial-college-london
slug: imperial-college-london-domain-security
source_filename: imperial-college-london-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.imperial.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:26:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: spiral.imperial.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 02:34:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: canvas.imperial.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:55:17 2027 GMT\n  hsts: null\ndomains:\n- domain: imperial.ac.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/imperial-college-london/security/imperial-college-london-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Russell Group
- United Kingdom
- London
- Research
- Institutional Repository
- Open Access
- Identity Federation
- LMS
- Library
---
