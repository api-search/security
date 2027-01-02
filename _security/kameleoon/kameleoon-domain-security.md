---
api_specs:
- filename: kameleoon-experiments-api-openapi.yml
  format: yaml
  label: Kameleoon Experiments API
  slug: kameleoon-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kameleoon/openapi/kameleoon-experiments-api-openapi.yml
- filename: kameleoon-personalizations-api-openapi.yml
  format: yaml
  label: Kameleoon Personalizations API
  slug: kameleoon-personalizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kameleoon/openapi/kameleoon-personalizations-api-openapi.yml
- filename: kameleoon-oauth-api-openapi.yml
  format: yaml
  label: Kameleoon O Auth API
  slug: kameleoon-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kameleoon/openapi/kameleoon-oauth-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kameleoon.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 06:55:51 2027 GMT
  host: www.kameleoon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: developers.kameleoon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
- cert_expires: Feb 10 05:13:33 2027 GMT
  host: api.kameleoon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kameleoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kameleoon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kameleoon
provider_slug: kameleoon
slug: kameleoon-domain-security
source_filename: kameleoon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kameleoon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:55:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.kameleoon.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\n- host: api.kameleoon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:13:33 2027 GMT\n  hsts: null\ndomains:\n- domain: kameleoon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 4\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kameleoon/security/kameleoon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Experimentation
- A/B Testing
- Personalization
- Feature Flags
- Artificial Intelligence
---
