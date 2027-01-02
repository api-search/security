---
api_specs:
- filename: tracellm-openapi-generated.yml
  format: yaml
  label: TraceLLM API
  slug: tracellm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracellm/openapi/_ae-authored/tracellm-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tracellm.in
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 13:10:49 2027 GMT
  host: tracellm.in
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 00:46:19 2027 GMT
  host: docs.tracellm.in
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.tracellm.in
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TraceLLM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TraceLLM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TraceLLM
provider_slug: tracellm
slug: tracellm-domain-security
source_filename: tracellm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tracellm.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:10:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tracellm.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 00:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tracellm.in\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: tracellm.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tracellm/security/tracellm-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
