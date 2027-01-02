---
api_specs:
- filename: au10tix-openapi.yml
  format: yaml
  label: AU10TIX Identity Verification API
  slug: au10tix-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/au10tix/openapi/_original/au10tix-openapi.yml
- filename: au10tix-openapi.yml
  format: yaml
  label: AU10TIX Document Authentication API
  slug: au10tix-document-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/au10tix/openapi/_original/au10tix-openapi.yml
- filename: au10tix-openapi.yml
  format: yaml
  label: AU10TIX Face Comparison & Liveness API
  slug: au10tix-face-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/au10tix/openapi/_original/au10tix-openapi.yml
- filename: au10tix-openapi.yml
  format: yaml
  label: AU10TIX Results API
  slug: au10tix-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/au10tix/openapi/_original/au10tix-openapi.yml
- filename: au10tix-openapi.yml
  format: yaml
  label: AU10TIX Webhooks API
  slug: au10tix-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/au10tix/openapi/_original/au10tix-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: au10tix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: au10tixservices.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 15:42:32 2027 GMT
  host: www.au10tix.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 31 08:40:50 2027 GMT
  host: eus-api.au10tixservices.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AU10TIX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AU10TIX, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AU10TIX
provider_slug: au10tix
slug: au10tix-domain-security
source_filename: au10tix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.au10tix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:42:32 2027 GMT\n  hsts: false\n- host: eus-api.au10tixservices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 08:40:50 2027 GMT\n  hsts: null\ndomains:\n- domain: au10tix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: au10tixservices.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/au10tix/security/au10tix-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity Verification
- Document Authentication
- KYC
- Biometrics
- Fraud Prevention
---
