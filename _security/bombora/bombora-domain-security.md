---
api_specs:
- filename: bombora-intent-api-openapi.yml
  format: yaml
  label: Bombora Intent API
  slug: bombora-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-intent-api-openapi.yml
- filename: bombora-accounts-api-openapi.yml
  format: yaml
  label: Bombora Accounts API
  slug: bombora-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-accounts-api-openapi.yml
- filename: bombora-activate-api-openapi.yml
  format: yaml
  label: Bombora Activate API
  slug: bombora-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-activate-api-openapi.yml
- filename: bombora-data-api-openapi.yml
  format: yaml
  label: Bombora Data API
  slug: bombora-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-data-api-openapi.yml
- filename: bombora-demographic-api-openapi.yml
  format: yaml
  label: Bombora Demographic API
  slug: bombora-demographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-demographic-api-openapi.yml
- filename: bombora-destinations-api-openapi.yml
  format: yaml
  label: Bombora Destinations API
  slug: bombora-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-destinations-api-openapi.yml
- filename: bombora-digital-audience-builder-dab-api-api-openapi.yml
  format: yaml
  label: Bombora Digital Audience Builder (DAB) API
  slug: bombora-digital-audience-builder-dab-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-digital-audience-builder-dab-api-api-openapi.yml
- filename: bombora-estimate-api-openapi.yml
  format: yaml
  label: Bombora Estimate API
  slug: bombora-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-estimate-api-openapi.yml
- filename: bombora-events-api-openapi.yml
  format: yaml
  label: Bombora Events API
  slug: bombora-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-events-api-openapi.yml
- filename: bombora-firmographic-api-openapi.yml
  format: yaml
  label: Bombora Firmographic API
  slug: bombora-firmographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-firmographic-api-openapi.yml
- filename: bombora-geographic-api-openapi.yml
  format: yaml
  label: Bombora Geographic API
  slug: bombora-geographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-geographic-api-openapi.yml
- filename: bombora-install-data-api-openapi.yml
  format: yaml
  label: Bombora Install Data API
  slug: bombora-install-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-install-data-api-openapi.yml
- filename: bombora-signaldefinition-api-openapi.yml
  format: yaml
  label: Bombora Signal Definition API
  slug: bombora-signaldefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-signaldefinition-api-openapi.yml
- filename: bombora-suspend-api-openapi.yml
  format: yaml
  label: Bombora Suspend API
  slug: bombora-suspend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-suspend-api-openapi.yml
- filename: bombora-oauth-api-openapi.yml
  format: yaml
  label: Bombora OAUTH API
  slug: bombora-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-oauth-api-openapi.yml
- filename: bombora-account-lists-api-openapi.yml
  format: yaml
  label: Bombora account lists API
  slug: bombora-account-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombora/openapi/bombora-account-lists-api-openapi.yml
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
  domain: bombora.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
hosts:
- cert_expires: Feb  2 21:09:29 2027 GMT
  host: bombora.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 11:30:38 2027 GMT
  host: developer.bombora.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 11:39:09 2027 GMT
  host: api.bombora.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bombora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bombora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bombora
provider_slug: bombora
slug: bombora-domain-security
source_filename: bombora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bombora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:09:29 2027 GMT\n  hsts: false\n- host: developer.bombora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:30:38 2027 GMT\n  hsts: null\n- host: api.bombora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:39:09 2027 GMT\n  hsts: null\ndomains:\n- domain: bombora.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bombora/security/bombora-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Intent Data
- B2B Intent
- Company Surge
- Account Based Marketing
- Sales Intelligence
- Marketing Intelligence
- Identity Resolution
- Audience Activation
- Data Cooperative
- Webhook
- Reference Data
- AdTech
- MarTech
- B2B
- Account Lists
- Digital Audience Builder
- OpenAPI
---
