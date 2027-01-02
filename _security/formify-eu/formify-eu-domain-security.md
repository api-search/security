---
api_specs:
- filename: formify-eu-account-api-openapi.yml
  format: yaml
  label: Formify Account API
  slug: formify-eu-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-account-api-openapi.yml
- filename: formify-eu-auth-api-openapi.yml
  format: yaml
  label: Formify Auth API
  slug: formify-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-auth-api-openapi.yml
- filename: formify-eu-docs-api-openapi.yml
  format: yaml
  label: Formify Docs API
  slug: formify-eu-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-docs-api-openapi.yml
- filename: formify-eu-drafts-api-openapi.yml
  format: yaml
  label: Formify Drafts API
  slug: formify-eu-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-drafts-api-openapi.yml
- filename: formify-eu-files-api-openapi.yml
  format: yaml
  label: Formify Files API
  slug: formify-eu-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-files-api-openapi.yml
- filename: formify-eu-links-api-openapi.yml
  format: yaml
  label: Formify Links API
  slug: formify-eu-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-links-api-openapi.yml
- filename: formify-eu-oauth-api-openapi.yml
  format: yaml
  label: Formify OAuth API
  slug: formify-eu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-oauth-api-openapi.yml
- filename: formify-eu-templates-api-openapi.yml
  format: yaml
  label: Formify Templates API
  slug: formify-eu-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-templates-api-openapi.yml
- filename: formify-eu-user-api-openapi.yml
  format: yaml
  label: Formify User API
  slug: formify-eu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-user-api-openapi.yml
- filename: formify-eu-webhooks-api-openapi.yml
  format: yaml
  label: Formify Webhooks API
  slug: formify-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formify-eu/openapi/formify-eu-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: formify.eu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 26 01:44:47 2027 GMT
  host: formify.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 16:07:19 2027 GMT
  host: developers.formify.eu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 10:18:48 2027 GMT
  host: docs-api.formify.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Formify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Formify
provider_slug: formify-eu
slug: formify-eu-domain-security
source_filename: formify-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formify.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 01:44:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.formify.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:07:19 2027 GMT\n  hsts: false\n- host: docs-api.formify.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:18:48 2027 GMT\n  hsts: null\ndomains:\n- domain: formify.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formify-eu/security/formify-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- E-signing
- Legal Tech
- Multilingual
---
