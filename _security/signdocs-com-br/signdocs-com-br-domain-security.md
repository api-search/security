---
api_specs:
- filename: signdocs-com-br-authentication-api-openapi.yml
  format: yaml
  label: signdocs-com-br Authentication API
  slug: signdocs-com-br-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-authentication-api-openapi.yml
- filename: signdocs-com-br-documents-api-openapi.yml
  format: yaml
  label: signdocs-com-br Documents API
  slug: signdocs-com-br-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-documents-api-openapi.yml
- filename: signdocs-com-br-envelopes-api-openapi.yml
  format: yaml
  label: signdocs-com-br Envelopes API
  slug: signdocs-com-br-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-envelopes-api-openapi.yml
- filename: signdocs-com-br-evidence-api-openapi.yml
  format: yaml
  label: signdocs-com-br Evidence API
  slug: signdocs-com-br-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-evidence-api-openapi.yml
- filename: signdocs-com-br-health-api-openapi.yml
  format: yaml
  label: signdocs-com-br Health API
  slug: signdocs-com-br-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-health-api-openapi.yml
- filename: signdocs-com-br-signing-api-openapi.yml
  format: yaml
  label: signdocs-com-br Signing API
  slug: signdocs-com-br-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-signing-api-openapi.yml
- filename: signdocs-com-br-signingsessions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Signing Sessions API
  slug: signdocs-com-br-signingsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-signingsessions-api-openapi.yml
- filename: signdocs-com-br-steps-api-openapi.yml
  format: yaml
  label: signdocs-com-br Steps API
  slug: signdocs-com-br-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-steps-api-openapi.yml
- filename: signdocs-com-br-transactions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Transactions API
  slug: signdocs-com-br-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-transactions-api-openapi.yml
- filename: signdocs-com-br-trustsessions-api-openapi.yml
  format: yaml
  label: signdocs-com-br Trust Sessions API
  slug: signdocs-com-br-trustsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-trustsessions-api-openapi.yml
- filename: signdocs-com-br-users-api-openapi.yml
  format: yaml
  label: signdocs-com-br Users API
  slug: signdocs-com-br-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-users-api-openapi.yml
- filename: signdocs-com-br-verification-api-openapi.yml
  format: yaml
  label: signdocs-com-br Verification API
  slug: signdocs-com-br-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-verification-api-openapi.yml
- filename: signdocs-com-br-webhooks-api-openapi.yml
  format: yaml
  label: signdocs-com-br Webhooks API
  slug: signdocs-com-br-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-webhooks-api-openapi.yml
- filename: signdocs-com-br-document-groups-api-openapi.yml
  format: yaml
  label: signdocs-com-br Document Groups API
  slug: signdocs-com-br-document-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signdocs-com-br/openapi/signdocs-com-br-document-groups-api-openapi.yml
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
  domain: signdocs.com.br
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Apr 21 00:44:06 2027 GMT
  host: signdocs.com.br
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: docs.signdocs.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: api.signdocs.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: signdocs-com-br Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for signdocs-com-br, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: signdocs-com-br
provider_slug: signdocs-com-br
slug: signdocs-com-br-domain-security
source_filename: signdocs-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signdocs.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 00:44:06 2027 GMT\n  hsts: false\n- host: docs.signdocs.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.signdocs.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: signdocs.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signdocs-com-br/security/signdocs-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Signature
- Brazil
- Document Management
---
