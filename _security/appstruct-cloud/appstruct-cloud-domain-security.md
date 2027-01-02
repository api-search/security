---
api_specs:
- filename: appstruct-cloud-analytics-api-openapi.yml
  format: yaml
  label: AppStruct Analytics API
  slug: appstruct-cloud-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-analytics-api-openapi.yml
- filename: appstruct-cloud-channels-api-openapi.yml
  format: yaml
  label: AppStruct Channels API
  slug: appstruct-cloud-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-channels-api-openapi.yml
- filename: appstruct-cloud-checks-api-openapi.yml
  format: yaml
  label: AppStruct Checks API
  slug: appstruct-cloud-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-checks-api-openapi.yml
- filename: appstruct-cloud-documents-api-openapi.yml
  format: yaml
  label: AppStruct Documents API
  slug: appstruct-cloud-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-documents-api-openapi.yml
- filename: appstruct-cloud-media-api-openapi.yml
  format: yaml
  label: AppStruct Media API
  slug: appstruct-cloud-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-media-api-openapi.yml
- filename: appstruct-cloud-posts-api-openapi.yml
  format: yaml
  label: AppStruct Posts API
  slug: appstruct-cloud-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-posts-api-openapi.yml
- filename: appstruct-cloud-presentations-api-openapi.yml
  format: yaml
  label: AppStruct Presentations API
  slug: appstruct-cloud-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-presentations-api-openapi.yml
- filename: appstruct-cloud-publishing-api-openapi.yml
  format: yaml
  label: AppStruct Publishing API
  slug: appstruct-cloud-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-publishing-api-openapi.yml
- filename: appstruct-cloud-reports-api-openapi.yml
  format: yaml
  label: AppStruct Reports API
  slug: appstruct-cloud-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-reports-api-openapi.yml
- filename: appstruct-cloud-sites-api-openapi.yml
  format: yaml
  label: AppStruct Sites API
  slug: appstruct-cloud-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-sites-api-openapi.yml
- filename: appstruct-cloud-spreadsheets-api-openapi.yml
  format: yaml
  label: AppStruct Spreadsheets API
  slug: appstruct-cloud-spreadsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-spreadsheets-api-openapi.yml
- filename: appstruct-cloud-values-api-openapi.yml
  format: yaml
  label: AppStruct Values API
  slug: appstruct-cloud-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-values-api-openapi.yml
- filename: appstruct-cloud-drafts-api-openapi.yml
  format: yaml
  label: AppStruct Drafts API
  slug: appstruct-cloud-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-drafts-api-openapi.yml
- filename: appstruct-cloud-editing-api-openapi.yml
  format: yaml
  label: AppStruct Editing API
  slug: appstruct-cloud-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appstruct-cloud/openapi/appstruct-cloud-editing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appstruct.cloud
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 20:35:50 2027 GMT
  host: appstruct.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AppStruct Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppStruct, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AppStruct
provider_slug: appstruct-cloud
slug: appstruct-cloud-domain-security
source_filename: appstruct-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appstruct.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:35:50 2027 GMT\n  hsts: false\ndomains:\n- domain: appstruct.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appstruct-cloud/security/appstruct-cloud-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- App Builder
- No-Code
- Workspace
- Documents
- Spreadsheets
- Presentations
- Social Media
- SEO
- MCP
---
