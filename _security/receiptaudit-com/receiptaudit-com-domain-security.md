---
api_specs:
- filename: receiptaudit-com-account-api-openapi.yml
  format: yaml
  label: Receipt Audit Account API
  slug: receiptaudit-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-account-api-openapi.yml
- filename: receiptaudit-com-feedback-api-openapi.yml
  format: yaml
  label: Receipt Audit Feedback API
  slug: receiptaudit-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-feedback-api-openapi.yml
- filename: receiptaudit-com-keys-api-openapi.yml
  format: yaml
  label: Receipt Audit Keys API
  slug: receiptaudit-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-keys-api-openapi.yml
- filename: receiptaudit-com-receipts-api-openapi.yml
  format: yaml
  label: Receipt Audit Receipts API
  slug: receiptaudit-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receiptaudit-com/openapi/receiptaudit-com-receipts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: receiptaudit.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 01:42:26 2027 GMT
  host: receiptaudit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Receipt Audit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Receipt Audit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Receipt Audit
provider_slug: receiptaudit-com
slug: receiptaudit-com-domain-security
source_filename: receiptaudit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: receiptaudit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 01:42:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: receiptaudit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/receiptaudit-com/security/receiptaudit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Fraud Prevention
- Receipts
- OpenAPI
---
