---
api_specs:
- filename: emidlabs-com-openapi-generated.yml
  format: yaml
  label: EmidLabs API
  slug: emidlabs-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emidlabs-com/openapi/_ae-authored/emidlabs-com-openapi-generated.yml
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
  domain: emidlabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 18:56:58 2027 GMT
  host: emidlabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.emidlabs.com
  https: false
  https_record:
    present: false
- host: backtest.emidlabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''backtest.em'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EmidLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EmidLabs, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: EmidLabs
provider_slug: emidlabs-com
slug: emidlabs-com-domain-security
source_filename: emidlabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emidlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:56:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.emidlabs.com\n  https_record:\n    present: false\n  https: false\n- host: backtest.emidlabs.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''backtest.em'\n  hsts: null\ndomains:\n- domain: emidlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emidlabs-com/security/emidlabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Quantitative
- Trading
- Infrastructure
---
