---
api_specs:
- filename: lund-publication-api-openapi.yml
  format: yaml
  label: Lund University Publications Search API
  slug: lund-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lund/openapi/lund-publication-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lu.se
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: swamid.se
  spf: true
hosts:
- cert_expires: Feb  8 10:05:43 2027 GMT
  host: www.lunduniversity.lu.se
  hsts: true
  hsts_max_age: 157680000
  https: true
  tls_version: TLSv1.3
- host: lup.lub.lu.se
  https: false
- cert_expires: Mar  9 14:46:21 2027 GMT
  host: swamid.se
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lund University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lund University, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lund University
provider_slug: lund
slug: lund-domain-security
source_filename: lund-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lunduniversity.lu.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:05:43 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\n- host: lup.lub.lu.se\n  https: false\n- host: swamid.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:46:21 2027 GMT\n  hsts: false\ndomains:\n- domain: lu.se\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: swamid.se\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lund/security/lund-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Sweden
- Europe
- Research
- Research Repository
- Publications
- Library
- Open Metadata
- Identity Federation
- OAI-PMH
---
