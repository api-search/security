---
api_specs:
- filename: digicert-account-api-openapi.yml
  format: yaml
  label: Digicert Account API
  slug: digicert-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digicert/openapi/digicert-account-api-openapi.yml
- filename: digicert-domain-api-openapi.yml
  format: yaml
  label: Digicert Domain API
  slug: digicert-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digicert/openapi/digicert-domain-api-openapi.yml
- filename: digicert-order-api-openapi.yml
  format: yaml
  label: Digicert Order API
  slug: digicert-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digicert/openapi/digicert-order-api-openapi.yml
- filename: digicert-organization-api-openapi.yml
  format: yaml
  label: Digicert Organization API
  slug: digicert-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digicert/openapi/digicert-organization-api-openapi.yml
- filename: digicert-user-api-openapi.yml
  format: yaml
  label: Digicert User API
  slug: digicert-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digicert/openapi/digicert-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: digicert.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: digicert.eu
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 23:59:59 2027 GMT
  host: www.digicert.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 23:59:59 2027 GMT
  host: dev.digicert.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 23:59:59 2027 GMT
  host: certcentral.digicert.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Digicert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digicert, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Digicert
provider_slug: digicert
slug: digicert-domain-security
source_filename: digicert-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.digicert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.digicert.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: certcentral.digicert.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: digicert.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: digicert.eu\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digicert/security/digicert-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Certificates
- Encryption
- PKI
- SSL
- TLS
---
