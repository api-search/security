---
api_specs:
- filename: veryfi-any-documents-api-openapi.yml
  format: yaml
  label: Veryfi Any Documents API
  slug: veryfi-any-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-any-documents-api-openapi.yml
- filename: veryfi-bank-statements-api-openapi.yml
  format: yaml
  label: Veryfi Bank Statements API
  slug: veryfi-bank-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-bank-statements-api-openapi.yml
- filename: veryfi-checks-api-openapi.yml
  format: yaml
  label: Veryfi Checks API
  slug: veryfi-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-checks-api-openapi.yml
- filename: veryfi-classification-api-openapi.yml
  format: yaml
  label: Veryfi Classification API
  slug: veryfi-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-classification-api-openapi.yml
- filename: veryfi-documents-api-openapi.yml
  format: yaml
  label: Veryfi Documents API
  slug: veryfi-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-documents-api-openapi.yml
- filename: veryfi-w-2-forms-api-openapi.yml
  format: yaml
  label: Veryfi W-2 Forms API
  slug: veryfi-w-2-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-w-2-forms-api-openapi.yml
- filename: veryfi-w-9-forms-api-openapi.yml
  format: yaml
  label: Veryfi W-9 Forms API
  slug: veryfi-w-9-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veryfi/openapi/veryfi-w-9-forms-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:security@veryfi.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: veryfi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 12:15:17 2027 GMT
  host: www.veryfi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:15:17 2027 GMT
  host: docs.veryfi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 12:15:17 2027 GMT
  host: api.veryfi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Veryfi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veryfi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Veryfi
provider_slug: veryfi
slug: veryfi-domain-security
source_filename: veryfi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.veryfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:15:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.veryfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:15:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.veryfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:15:17 2027 GMT\n  hsts: null\ndomains:\n- domain: veryfi.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:security@veryfi.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veryfi/security/veryfi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Document Processing
- Finance
- Invoices
- OCR
- Receipts
- Tax Forms
---
