---
api_specs:
- filename: ipqualityscore-device-fingerprint-api-openapi.yml
  format: yaml
  label: IPQualityScore Device Fingerprint API
  slug: ipqualityscore-device-fingerprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-device-fingerprint-api-openapi.yml
- filename: ipqualityscore-email-validation-api-openapi.yml
  format: yaml
  label: IPQualityScore Email Validation API
  slug: ipqualityscore-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-email-validation-api-openapi.yml
- filename: ipqualityscore-ip-reputation-api-openapi.yml
  format: yaml
  label: IPQualityScore IP Reputation API
  slug: ipqualityscore-ip-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-ip-reputation-api-openapi.yml
- filename: ipqualityscore-leaked-data-api-openapi.yml
  format: yaml
  label: IPQualityScore Leaked Data API
  slug: ipqualityscore-leaked-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-leaked-data-api-openapi.yml
- filename: ipqualityscore-phone-validation-api-openapi.yml
  format: yaml
  label: IPQualityScore Phone Validation API
  slug: ipqualityscore-phone-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-phone-validation-api-openapi.yml
- filename: ipqualityscore-url-scanner-api-openapi.yml
  format: yaml
  label: IPQualityScore URL Scanner API
  slug: ipqualityscore-url-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipqualityscore/openapi/ipqualityscore-url-scanner-api-openapi.yml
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
  domain: ipqualityscore.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 21 12:37:05 2027 GMT
  host: www.ipqualityscore.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IPQualityScore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IPQualityScore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: IPQualityScore
provider_slug: ipqualityscore
slug: ipqualityscore-domain-security
source_filename: ipqualityscore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ipqualityscore.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 12:37:05 2027 GMT\n  hsts: false\ndomains:\n- domain: ipqualityscore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ipqualityscore/security/ipqualityscore-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fraud Prevention
- IP Reputation
- Proxy Detection
- Email Verification
- Threat Intelligence
---
