---
api_specs:
- filename: premierletters-com-agent-api-openapi.yml
  format: yaml
  label: Premier Letters Agent API
  slug: premierletters-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-agent-api-openapi.yml
- filename: premierletters-com-auth-api-openapi.yml
  format: yaml
  label: Premier Letters Auth API
  slug: premierletters-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-auth-api-openapi.yml
- filename: premierletters-com-balance-api-openapi.yml
  format: yaml
  label: Premier Letters Balance API
  slug: premierletters-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-balance-api-openapi.yml
- filename: premierletters-com-catalog-api-openapi.yml
  format: yaml
  label: Premier Letters Catalog API
  slug: premierletters-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-catalog-api-openapi.yml
- filename: premierletters-com-config-api-openapi.yml
  format: yaml
  label: Premier Letters Config API
  slug: premierletters-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-config-api-openapi.yml
- filename: premierletters-com-orders-api-openapi.yml
  format: yaml
  label: Premier Letters Orders API
  slug: premierletters-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-orders-api-openapi.yml
- filename: premierletters-com-payment-api-openapi.yml
  format: yaml
  label: Premier Letters Payment API
  slug: premierletters-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-payment-api-openapi.yml
- filename: premierletters-com-preview-api-openapi.yml
  format: yaml
  label: Premier Letters Preview API
  slug: premierletters-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-preview-api-openapi.yml
- filename: premierletters-com-styles-api-openapi.yml
  format: yaml
  label: Premier Letters Styles API
  slug: premierletters-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-styles-api-openapi.yml
- filename: premierletters-com-validate-api-openapi.yml
  format: yaml
  label: Premier Letters Validate API
  slug: premierletters-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-validate-api-openapi.yml
- filename: premierletters-com-webhooks-api-openapi.yml
  format: yaml
  label: Premier Letters Webhooks API
  slug: premierletters-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premierletters-com/openapi/premierletters-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: premierletters.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 12:23:43 2027 GMT
  host: premierletters.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 07:19:10 2027 GMT
  host: www.premierletters.com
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
name: Premier Letters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Premier Letters, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Premier Letters
provider_slug: premierletters-com
slug: premierletters-com-domain-security
source_filename: premierletters-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: premierletters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:23:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.premierletters.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:19:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: premierletters.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/premierletters-com/security/premierletters-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Handwritten
- Mail
- Real Paper
- Business
---
