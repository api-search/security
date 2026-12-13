---
api_specs:
- filename: advance-intelligence-group-authentication-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Authentication API
  slug: advance-intelligence-group-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-authentication-api-openapi.yml
- filename: advance-intelligence-group-document-verification-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Document Verification API
  slug: advance-intelligence-group-document-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-document-verification-api-openapi.yml
- filename: advance-intelligence-group-face-recognition-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Face Recognition API
  slug: advance-intelligence-group-face-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-face-recognition-api-openapi.yml
- filename: advance-intelligence-group-ocr-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group OCR API
  slug: advance-intelligence-group-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-ocr-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: advancegroup.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: advance.ai
  spf: true
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: advancegroup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: doc.advance.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.advance.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Advance Intelligence Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Advance Intelligence Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Advance Intelligence Group
provider_slug: advance-intelligence-group
slug: advance-intelligence-group-domain-security
source_filename: advance-intelligence-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: advancegroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.advance.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.advance.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: advancegroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: advance.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advance-intelligence-group/security/advance-intelligence-group-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Identity Verification
- KYC
- AML
- Face Recognition
- OCR
- Artificial Intelligence
- Risk Management
- Singapore
---
