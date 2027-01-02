---
api_specs:
- filename: stepzen-account-api-openapi.yml
  format: yaml
  label: StepZen Account API
  slug: stepzen-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stepzen/openapi/stepzen-account-api-openapi.yml
- filename: stepzen-api-keys-api-openapi.yml
  format: yaml
  label: StepZen API Keys API
  slug: stepzen-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stepzen/openapi/stepzen-api-keys-api-openapi.yml
- filename: stepzen-endpoints-api-openapi.yml
  format: yaml
  label: StepZen Endpoints API
  slug: stepzen-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stepzen/openapi/stepzen-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stepzen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- host: stepzen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''stepzen.com'
- cert_expires: Jun 13 11:46:04 2027 GMT
  host: dashboard.ibm.stepzen.com
  hsts: false
  https: true
  https_record:
    alpn:
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StepZen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StepZen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: StepZen
provider_slug: stepzen
slug: stepzen-domain-security
source_filename: stepzen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stepzen.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''stepzen.com'\n  hsts: null\n- host: dashboard.ibm.stepzen.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 11:46:04 2027 GMT\n  hsts: false\ndomains:\n- domain: stepzen.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n   \
  \ published: false\n"
source_yaml_url: https://artifacts.apis.io/stepzen/security/stepzen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Backend Integration
- GraphQL
- API Gateway
- REST to GraphQL
- IBM
- Data Federation
---
