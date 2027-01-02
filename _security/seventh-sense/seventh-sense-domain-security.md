---
api_specs:
- filename: seventh-sense-collections-api-openapi.yml
  format: yaml
  label: Seventh Sense Collections API
  slug: seventh-sense-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seventh-sense/openapi/seventh-sense-collections-api-openapi.yml
- filename: seventh-sense-face-anti-spoofing-liveness-api-openapi.yml
  format: yaml
  label: Seventh Sense Face Anti-Spoofing / Liveness API
  slug: seventh-sense-face-anti-spoofing-liveness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seventh-sense/openapi/seventh-sense-face-anti-spoofing-liveness-api-openapi.yml
- filename: seventh-sense-face-verification-api-openapi.yml
  format: yaml
  label: Seventh Sense Face Verification API
  slug: seventh-sense-face-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seventh-sense/openapi/seventh-sense-face-verification-api-openapi.yml
- filename: seventh-sense-persons-api-openapi.yml
  format: yaml
  label: Seventh Sense Persons API
  slug: seventh-sense-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seventh-sense/openapi/seventh-sense-persons-api-openapi.yml
- filename: seventh-sense-search-api-openapi.yml
  format: yaml
  label: Seventh Sense Search API
  slug: seventh-sense-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seventh-sense/openapi/seventh-sense-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: seventhsense.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opencv.fr
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 01:46:50 2027 GMT
  host: seventhsense.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 00:19:15 2027 GMT
  host: us.opencv.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Seventh Sense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seventh Sense, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Seventh Sense
provider_slug: seventh-sense
slug: seventh-sense-domain-security
source_filename: seventh-sense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seventhsense.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:46:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us.opencv.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:19:15 2027 GMT\n  hsts: null\ndomains:\n- domain: seventhsense.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opencv.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seventh-sense/security/seventh-sense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Face Recognition
- Biometrics
- Identity Verification
- Liveness Detection
- Artificial Intelligence
- Computer Vision
- Security
---
