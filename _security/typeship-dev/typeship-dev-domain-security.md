---
api_specs:
- filename: typeship-dev-api-keys-api-openapi.yml
  format: yaml
  label: Typeship API Keys API
  slug: typeship-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-api-keys-api-openapi.yml
- filename: typeship-dev-deliveries-api-openapi.yml
  format: yaml
  label: Typeship Deliveries API
  slug: typeship-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-deliveries-api-openapi.yml
- filename: typeship-dev-drafts-api-openapi.yml
  format: yaml
  label: Typeship Drafts API
  slug: typeship-dev-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-drafts-api-openapi.yml
- filename: typeship-dev-files-api-openapi.yml
  format: yaml
  label: Typeship Files API
  slug: typeship-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-files-api-openapi.yml
- filename: typeship-dev-generations-api-openapi.yml
  format: yaml
  label: Typeship Generations API
  slug: typeship-dev-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-generations-api-openapi.yml
- filename: typeship-dev-organization-api-openapi.yml
  format: yaml
  label: Typeship Organization API
  slug: typeship-dev-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-organization-api-openapi.yml
- filename: typeship-dev-packages-api-openapi.yml
  format: yaml
  label: Typeship Packages API
  slug: typeship-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-packages-api-openapi.yml
- filename: typeship-dev-projects-api-openapi.yml
  format: yaml
  label: Typeship Projects API
  slug: typeship-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-projects-api-openapi.yml
- filename: typeship-dev-releases-api-openapi.yml
  format: yaml
  label: Typeship Releases API
  slug: typeship-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-releases-api-openapi.yml
- filename: typeship-dev-spec-revisions-api-openapi.yml
  format: yaml
  label: Typeship Spec Revisions API
  slug: typeship-dev-spec-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-spec-revisions-api-openapi.yml
- filename: typeship-dev-specs-api-openapi.yml
  format: yaml
  label: Typeship Specs API
  slug: typeship-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-specs-api-openapi.yml
- filename: typeship-dev-targets-api-openapi.yml
  format: yaml
  label: Typeship Targets API
  slug: typeship-dev-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-targets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: typeship.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 10:40:32 2027 GMT
  host: typeship.dev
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
name: Typeship Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Typeship, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Typeship
provider_slug: typeship-dev
slug: typeship-dev-domain-security
source_filename: typeship-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: typeship.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:40:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: typeship.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/typeship-dev/security/typeship-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent Experience
- API Generation
- SDK
- CLI
- MCP
---
