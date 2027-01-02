---
api_specs:
- filename: uk-caa-consultations-api-openapi.yml
  format: yaml
  label: CAA Consultations API
  slug: caa-consultations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uk-caa/openapi/uk-caa-consultations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: caa.co.uk
  spf: true
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: www.caa.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:06:41 2027 GMT
  host: consultations.caa.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UK Civil Aviation Authority Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UK Civil Aviation Authority, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UK Civil Aviation Authority
provider_slug: uk-caa
slug: uk-caa-domain-security
source_filename: uk-caa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caa.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: consultations.caa.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:06:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: caa.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uk-caa/security/uk-caa-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- United Kingdom
- Aviation
- Airlines
- Airports
- Regulator
- Government
- Consumer Protection
- Open Data
---
