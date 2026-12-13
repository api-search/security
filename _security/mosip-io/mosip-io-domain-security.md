---
api_specs:
- filename: mosip-io-openapi-generated.yml
  format: yaml
  label: MOSIP API
  slug: mosip-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosip-io/openapi/_ae-authored/mosip-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: mosip.io
  spf: true
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.mosip.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MOSIP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MOSIP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MOSIP
provider_slug: mosip-io
slug: mosip-io-domain-security
source_filename: mosip-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mosip.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mosip.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/mosip-io/security/mosip-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Open Source
- Digital Public Good
- Government
- Modular
---
