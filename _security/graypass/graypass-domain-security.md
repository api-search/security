---
api_specs:
- filename: graypass-canonical-api-openapi.yml
  format: yaml
  label: GrayPass Canonical API
  slug: graypass-canonical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graypass/openapi/graypass-canonical-api-openapi.yml
- filename: graypass-public-api-openapi.yml
  format: yaml
  label: GrayPass Public API
  slug: graypass-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/graypass/openapi/graypass-public-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: graypass.com
  spf: true
hosts:
- cert_expires: Feb 19 02:11:22 2027 GMT
  host: graypass.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GrayPass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrayPass, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GrayPass
provider_slug: graypass
slug: graypass-domain-security
source_filename: graypass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: graypass.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:11:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: graypass.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/graypass/security/graypass-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Security
- Fraud Prevention
- Behavioral Biometrics
- AI Agents
- Identity
- Authorization
---
