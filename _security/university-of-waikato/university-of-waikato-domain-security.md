---
api_specs:
- filename: university-of-waikato-authentication-api-openapi.yml
  format: yaml
  label: University of Waikato Authentication API
  slug: university-of-waikato-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-waikato/openapi/university-of-waikato-authentication-api-openapi.yml
- filename: university-of-waikato-discovery-api-openapi.yml
  format: yaml
  label: University of Waikato Discovery API
  slug: university-of-waikato-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-waikato/openapi/university-of-waikato-discovery-api-openapi.yml
- filename: university-of-waikato-session-api-openapi.yml
  format: yaml
  label: University of Waikato Session API
  slug: university-of-waikato-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-waikato/openapi/university-of-waikato-session-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: waikato.ac.nz
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Jan  8 14:09:48 2027 GMT
  host: www.waikato.ac.nz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 15:28:33 2027 GMT
  host: researchcommons.waikato.ac.nz
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 24 15:28:33 2027 GMT
  host: elearn.waikato.ac.nz
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Waikato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Waikato, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: University of Waikato
provider_slug: university-of-waikato
slug: university-of-waikato-domain-security
source_filename: university-of-waikato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.waikato.ac.nz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 14:09:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: researchcommons.waikato.ac.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:28:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: elearn.waikato.ac.nz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 15:28:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: waikato.ac.nz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-waikato/security/university-of-waikato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- New Zealand
- Research
- Research Repository
- Open Access
- OAI-PMH
- Identity Federation
- SAML
- LMS
- Machine Learning
---
