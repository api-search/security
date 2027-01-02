---
api_specs:
- filename: lse-lti-api-openapi.yml
  format: yaml
  label: London School of Economics and Political Science LTI API
  slug: lse-lti-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lse/openapi/lse-lti-api-openapi.yml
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
  domain: lse.ac.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: www.lse.ac.uk
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: gate.library.lse.ac.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 20 22:58:13 2027 GMT
  host: researchonline.lse.ac.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: London School of Economics and Political Science Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for London School of Economics and Political Science, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: London School of Economics and Political Science
provider_slug: lse
slug: lse-domain-security
source_filename: lse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lse.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: gate.library.lse.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\n- host: researchonline.lse.ac.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:58:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lse.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lse/security/lse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Social Sciences
- Identity Federation
- LMS
- Research Repository
- Library
- Open Research
- OAI-PMH
- SAML
- LTI
- IIIF
---
