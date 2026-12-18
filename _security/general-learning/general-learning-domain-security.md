---
api_specs:
- filename: general-learning-resources-api-openapi.yml
  format: yaml
  label: General Learning Resources API
  slug: general-learning-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-learning/openapi/general-learning-resources-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: generallearning.com
  spf: true
hosts:
- cert_expires: Feb 26 11:29:12 2027 GMT
  host: generallearning.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: General Learning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for General Learning, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: General Learning
provider_slug: general-learning
slug: general-learning-domain-security
source_filename: general-learning-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: generallearning.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:29:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: generallearning.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/general-learning/security/general-learning-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Education
- EdTech
- Artificial Intelligence
- AI Tutoring
- Test Preparation
- Y Combinator
---
