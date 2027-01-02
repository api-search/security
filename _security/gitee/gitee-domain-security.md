---
api_specs:
- filename: gitee-enterprises-api-openapi.yml
  format: yaml
  label: Gitee Enterprises API
  slug: gitee-enterprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-enterprises-api-openapi.yml
- filename: gitee-gists-api-openapi.yml
  format: yaml
  label: Gitee Gists API
  slug: gitee-gists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-gists-api-openapi.yml
- filename: gitee-issues-api-openapi.yml
  format: yaml
  label: Gitee Issues API
  slug: gitee-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-issues-api-openapi.yml
- filename: gitee-organizations-api-openapi.yml
  format: yaml
  label: Gitee Organizations API
  slug: gitee-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-organizations-api-openapi.yml
- filename: gitee-pull-requests-api-openapi.yml
  format: yaml
  label: Gitee Pull Requests API
  slug: gitee-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-pull-requests-api-openapi.yml
- filename: gitee-repositories-api-openapi.yml
  format: yaml
  label: Gitee Repositories API
  slug: gitee-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-repositories-api-openapi.yml
- filename: gitee-search-api-openapi.yml
  format: yaml
  label: Gitee Search API
  slug: gitee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-search-api-openapi.yml
- filename: gitee-users-api-openapi.yml
  format: yaml
  label: Gitee Users API
  slug: gitee-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-users-api-openapi.yml
- filename: gitee-webhooks-api-openapi.yml
  format: yaml
  label: Gitee Webhooks API
  slug: gitee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - gitee.com-31ba39d0fd3.baiduads.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: gitee.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: gitee.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gitee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gitee, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Gitee
provider_slug: gitee
slug: gitee-domain-security
source_filename: gitee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gitee.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gitee.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - gitee.com-31ba39d0fd3.baiduads.com.\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitee/security/gitee-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Code Hosting
- Version Control
- Git Hosting
- Repositories
- Pull Requests
- Issue Tracking
- DevOps
- Open Source
- China
---
