---
api_specs:
- filename: detectlanguage-account-api-openapi.yml
  format: yaml
  label: DetectLanguage Account API
  slug: detectlanguage-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectlanguage/openapi/detectlanguage-account-api-openapi.yml
- filename: detectlanguage-detection-api-openapi.yml
  format: yaml
  label: DetectLanguage Detection API
  slug: detectlanguage-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectlanguage/openapi/detectlanguage-detection-api-openapi.yml
- filename: detectlanguage-languages-api-openapi.yml
  format: yaml
  label: DetectLanguage Languages API
  slug: detectlanguage-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectlanguage/openapi/detectlanguage-languages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: detectlanguage.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 20:04:16 2027 GMT
  host: detectlanguage.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: ws.detectlanguage.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DetectLanguage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DetectLanguage, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DetectLanguage
provider_slug: detectlanguage
slug: detectlanguage-domain-security
source_filename: detectlanguage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: detectlanguage.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:04:16 2027 GMT\n  hsts: false\n- host: ws.detectlanguage.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: detectlanguage.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/detectlanguage/security/detectlanguage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Language Detection
- Natural Language Processing
- Text Analysis
- Machine Learning
- Multilingual
---
