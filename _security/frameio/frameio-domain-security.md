---
api_specs:
- filename: frameio-accounts-api-openapi.yml
  format: yaml
  label: Frame.io Accounts API
  slug: frameio-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-accounts-api-openapi.yml
- filename: frameio-collections-api-openapi.yml
  format: yaml
  label: Frame.io Collections API
  slug: frameio-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-collections-api-openapi.yml
- filename: frameio-comments-api-openapi.yml
  format: yaml
  label: Frame.io Comments API
  slug: frameio-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-comments-api-openapi.yml
- filename: frameio-custom-actions-api-openapi.yml
  format: yaml
  label: Frame.io Custom Actions API
  slug: frameio-custom-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-custom-actions-api-openapi.yml
- filename: frameio-files-api-openapi.yml
  format: yaml
  label: Frame.io Files API
  slug: frameio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-files-api-openapi.yml
- filename: frameio-folder-permissions-api-openapi.yml
  format: yaml
  label: Frame.io Folder Permissions API
  slug: frameio-folder-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-folder-permissions-api-openapi.yml
- filename: frameio-folders-api-openapi.yml
  format: yaml
  label: Frame.io Folders API
  slug: frameio-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-folders-api-openapi.yml
- filename: frameio-groups-api-openapi.yml
  format: yaml
  label: Frame.io Groups API
  slug: frameio-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-groups-api-openapi.yml
- filename: frameio-metadata-api-openapi.yml
  format: yaml
  label: Frame.io Metadata API
  slug: frameio-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-metadata-api-openapi.yml
- filename: frameio-metadata-fields-api-openapi.yml
  format: yaml
  label: Frame.io Metadata Fields API
  slug: frameio-metadata-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-metadata-fields-api-openapi.yml
- filename: frameio-project-permissions-api-openapi.yml
  format: yaml
  label: Frame.io Project Permissions API
  slug: frameio-project-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-project-permissions-api-openapi.yml
- filename: frameio-projects-api-openapi.yml
  format: yaml
  label: Frame.io Projects API
  slug: frameio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-projects-api-openapi.yml
- filename: frameio-search-api-openapi.yml
  format: yaml
  label: Frame.io Search API
  slug: frameio-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-search-api-openapi.yml
- filename: frameio-shares-api-openapi.yml
  format: yaml
  label: Frame.io Shares API
  slug: frameio-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-shares-api-openapi.yml
- filename: frameio-users-api-openapi.yml
  format: yaml
  label: Frame.io Users API
  slug: frameio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-users-api-openapi.yml
- filename: frameio-version-stacks-api-openapi.yml
  format: yaml
  label: Frame.io Version Stacks API
  slug: frameio-version-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-version-stacks-api-openapi.yml
- filename: frameio-webhooks-api-openapi.yml
  format: yaml
  label: Frame.io Webhooks API
  slug: frameio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-webhooks-api-openapi.yml
- filename: frameio-workspace-permissions-api-openapi.yml
  format: yaml
  label: Frame.io Workspace Permissions API
  slug: frameio-workspace-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-workspace-permissions-api-openapi.yml
- filename: frameio-workspaces-api-openapi.yml
  format: yaml
  label: Frame.io Workspaces API
  slug: frameio-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-workspaces-api-openapi.yml
- filename: frameio-accountpermissions-api-openapi.yml
  format: yaml
  label: Frame.io Accountpermissions API
  slug: frameio-accountpermissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameio/openapi/frameio-accountpermissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: frame.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Jan 30 02:21:28 2027 GMT
  host: www.frame.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 20:20:19 2027 GMT
  host: developer.frame.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: api.frame.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Frame.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Frame.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Frame.io
provider_slug: frameio
slug: frameio-domain-security
source_filename: frameio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.frame.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:21:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.frame.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 20:20:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.frame.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: frame.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n\
  \  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frameio/security/frameio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Media
- Video
- Collaboration
- Review And Approval
- Media Production
- Adobe
- Content
---
