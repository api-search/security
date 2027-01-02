---
api_specs:
- filename: azuqua-account-api-openapi.yml
  format: yaml
  label: Azuqua Account API
  slug: azuqua-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-account-api-openapi.yml
- filename: azuqua-accounts-api-openapi.yml
  format: yaml
  label: Azuqua Accounts API
  slug: azuqua-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-accounts-api-openapi.yml
- filename: azuqua-connectors-api-openapi.yml
  format: yaml
  label: Azuqua Connectors API
  slug: azuqua-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-connectors-api-openapi.yml
- filename: azuqua-flo-api-openapi.yml
  format: yaml
  label: Azuqua Flo API
  slug: azuqua-flo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-flo-api-openapi.yml
- filename: azuqua-folder-api-openapi.yml
  format: yaml
  label: Azuqua Folder API
  slug: azuqua-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-folder-api-openapi.yml
- filename: azuqua-folders-api-openapi.yml
  format: yaml
  label: Azuqua Folders API
  slug: azuqua-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-folders-api-openapi.yml
- filename: azuqua-org-api-openapi.yml
  format: yaml
  label: Azuqua Org API
  slug: azuqua-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-org-api-openapi.yml
- filename: azuqua-user-api-openapi.yml
  format: yaml
  label: Azuqua User API
  slug: azuqua-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azuqua/openapi/azuqua-user-api-openapi.yml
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
  domain: azuqua.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 15:41:08 2027 GMT
  host: azuqua.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.azuqua.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Azuqua Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azuqua, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Azuqua
provider_slug: azuqua
slug: azuqua-domain-security
source_filename: azuqua-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: azuqua.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:41:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.azuqua.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: azuqua.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/azuqua/security/azuqua-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Integration
- iPaaS
- Workflow Automation
- Integration Platform
- Automation
- Connectors
- No-Code
---
