---
api_specs:
- filename: coterie-applications-api-openapi.yml
  format: yaml
  label: Coterie Insurance Applications API
  slug: coterie-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-applications-api-openapi.yml
- filename: coterie-documents-api-openapi.yml
  format: yaml
  label: Coterie Insurance Documents API
  slug: coterie-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-documents-api-openapi.yml
- filename: coterie-industry-api-openapi.yml
  format: yaml
  label: Coterie Insurance Industry API
  slug: coterie-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-industry-api-openapi.yml
- filename: coterie-policies-api-openapi.yml
  format: yaml
  label: Coterie Insurance Policies API
  slug: coterie-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-policies-api-openapi.yml
- filename: coterie-quotes-api-openapi.yml
  format: yaml
  label: Coterie Insurance Quotes API
  slug: coterie-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-quotes-api-openapi.yml
- filename: coterie-webhooks-api-openapi.yml
  format: yaml
  label: Coterie Insurance Webhooks API
  slug: coterie-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-webhooks-api-openapi.yml
- filename: coterie-authentication-api-openapi.yml
  format: yaml
  label: Coterie Insurance Authentication API
  slug: coterie-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-authentication-api-openapi.yml
- filename: coterie-health-monitoring-api-openapi.yml
  format: yaml
  label: Coterie Insurance Health Monitoring API
  slug: coterie-health-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-health-monitoring-api-openapi.yml
- filename: coterie-policy-api-openapi.yml
  format: yaml
  label: Coterie Insurance Policy API
  slug: coterie-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-policy-api-openapi.yml
- filename: coterie-quote-api-openapi.yml
  format: yaml
  label: Coterie Insurance Quote API
  slug: coterie-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coterie/openapi/coterie-quote-api-openapi.yml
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
  domain: coterieinsurance.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - dropbox
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jan 26 17:27:23 2027 GMT
  host: coterieinsurance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 20:45:34 2027 GMT
  host: docs.coterieinsurance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.coterieinsurance.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coterie Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coterie Insurance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coterie Insurance
provider_slug: coterie
slug: coterie-domain-security
source_filename: coterie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coterieinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:27:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.coterieinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:45:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.coterieinsurance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: coterieinsurance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coterie/security/coterie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Insurance
- Commercial Insurance
- Small Business
- Embedded Insurance
- Insurtech
---
