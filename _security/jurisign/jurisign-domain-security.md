---
api_specs:
- filename: jurisign-account-api-openapi.yml
  format: yaml
  label: JuriSign Account API
  slug: jurisign-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-account-api-openapi.yml
- filename: jurisign-authentication-api-openapi.yml
  format: yaml
  label: JuriSign Authentication API
  slug: jurisign-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-authentication-api-openapi.yml
- filename: jurisign-bulk-api-openapi.yml
  format: yaml
  label: JuriSign Bulk API
  slug: jurisign-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-bulk-api-openapi.yml
- filename: jurisign-documents-api-openapi.yml
  format: yaml
  label: JuriSign Documents API
  slug: jurisign-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-documents-api-openapi.yml
- filename: jurisign-public-forms-api-openapi.yml
  format: yaml
  label: JuriSign Public Forms API
  slug: jurisign-public-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-public-forms-api-openapi.yml
- filename: jurisign-sign-requests-api-openapi.yml
  format: yaml
  label: JuriSign Sign Requests API
  slug: jurisign-sign-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-sign-requests-api-openapi.yml
- filename: jurisign-templates-api-openapi.yml
  format: yaml
  label: JuriSign Templates API
  slug: jurisign-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-templates-api-openapi.yml
- filename: jurisign-webhooks-api-openapi.yml
  format: yaml
  label: JuriSign Webhooks API
  slug: jurisign-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurisign/openapi/jurisign-webhooks-api-openapi.yml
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
  domain: jurisign.fr
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 25 19:13:59 2027 GMT
  host: www.jurisign.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 19:13:59 2027 GMT
  host: jurisign.fr
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: JuriSign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JuriSign, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: JuriSign
provider_slug: jurisign
slug: jurisign-domain-security
source_filename: jurisign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jurisign.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: jurisign.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 19:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: jurisign.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jurisign/security/jurisign-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- eIDAS
- PDF
- Webhook
- OTP
- GDPR
- France
- Legal Tech
- Identity Verification
- Audit Trail
- Data Residency EU
---
