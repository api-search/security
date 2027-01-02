---
api_specs:
- filename: kno2-attachments-api-openapi.yml
  format: yaml
  label: Kno2 Attachments API
  slug: kno2-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kno2/openapi/kno2-attachments-api-openapi.yml
- filename: kno2-authentication-api-openapi.yml
  format: yaml
  label: Kno2 Authentication API
  slug: kno2-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kno2/openapi/kno2-authentication-api-openapi.yml
- filename: kno2-directory-api-openapi.yml
  format: yaml
  label: Kno2 Directory API
  slug: kno2-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kno2/openapi/kno2-directory-api-openapi.yml
- filename: kno2-intake-api-openapi.yml
  format: yaml
  label: Kno2 Intake API
  slug: kno2-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kno2/openapi/kno2-intake-api-openapi.yml
- filename: kno2-messaging-api-openapi.yml
  format: yaml
  label: Kno2 Messaging API
  slug: kno2-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kno2/openapi/kno2-messaging-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kno2.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - microsoft
  - slack
hosts:
- cert_expires: Jan 21 04:24:20 2027 GMT
  host: kno2.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 06:20:25 2027 GMT
  host: developer.kno2.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kno2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kno2, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Kno2
provider_slug: kno2
slug: kno2-domain-security
source_filename: kno2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kno2.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:24:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.kno2.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:20:25 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: kno2.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kno2/security/kno2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Interoperability
- Clinical Records
- Health Information Exchange
- Direct Secure Messaging
- FHIR
- Clinical Documents
- Patient Records
- Healthcare
- HIE
- Care Coordination
- QHIN
- TEFCA
- Carequality
---
