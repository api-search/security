---
api_specs:
- filename: nationwide-building-society-atm-api-openapi.yml
  format: yaml
  label: Nationwide Building Society ATM API
  slug: nationwide-building-society-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nationwide-building-society/openapi/nationwide-building-society-atm-api-openapi.yml
- filename: nationwide-building-society-branch-api-openapi.yml
  format: yaml
  label: Nationwide Building Society Branch API
  slug: nationwide-building-society-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nationwide-building-society/openapi/nationwide-building-society-branch-api-openapi.yml
- filename: nationwide-building-society-pca-api-openapi.yml
  format: yaml
  label: Nationwide Building Society PCA API
  slug: nationwide-building-society-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nationwide-building-society/openapi/nationwide-building-society-pca-api-openapi.yml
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
  domain: nationwide.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: www.nationwide.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: developer.nationwide.co.uk
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.nationwide.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nationwide Building Society Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nationwide Building Society, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nationwide Building Society
provider_slug: nationwide-building-society
slug: nationwide-building-society-domain-security
source_filename: nationwide-building-society-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nationwide.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.nationwide.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\n- host: api.nationwide.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: nationwide.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n\
  \  - microsoft\n  - miro\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nationwide-building-society/security/nationwide-building-society-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Banking
- Building Society
- Open Banking
- PSD2
- OBIE
- CMA9
- United Kingdom
- Payments
- Account Information
---
