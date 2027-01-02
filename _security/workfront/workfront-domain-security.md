---
api_specs:
- filename: workfront-fields-api-openapi.yml
  format: yaml
  label: Adobe Workfront Fields API
  slug: workfront-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-fields-api-openapi.yml
- filename: workfront-permissions-api-openapi.yml
  format: yaml
  label: Adobe Workfront Permissions API
  slug: workfront-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-permissions-api-openapi.yml
- filename: workfront-record-types-api-openapi.yml
  format: yaml
  label: Adobe Workfront Record Types API
  slug: workfront-record-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-record-types-api-openapi.yml
- filename: workfront-records-api-openapi.yml
  format: yaml
  label: Adobe Workfront Records API
  slug: workfront-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-records-api-openapi.yml
- filename: workfront-views-api-openapi.yml
  format: yaml
  label: Adobe Workfront Views API
  slug: workfront-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-views-api-openapi.yml
- filename: workfront-workspaces-api-openapi.yml
  format: yaml
  label: Adobe Workfront Workspaces API
  slug: workfront-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workfront/openapi/workfront-workspaces-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adobe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: business.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: experienceleague.adobe.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: mcp.workfront.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Workfront Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Workfront, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Workfront
provider_slug: workfront
slug: workfront-domain-security
source_filename: workfront-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: experienceleague.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: mcp.workfront.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workfront/security/workfront-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Work Management
- Project Management
- Marketing Operations
- Creative Operations
- Collaboration
- Approvals
- Resource Management
- Workflow Automation
- Enterprise Software
- Adobe
- MCP
---
