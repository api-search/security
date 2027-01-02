---
api_specs:
- filename: multi-upload-tool-com-accounts-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Accounts API
  slug: multi-upload-tool-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-accounts-api-openapi.yml
- filename: multi-upload-tool-com-ai-api-openapi.yml
  format: yaml
  label: Multi Upload Tool AI API
  slug: multi-upload-tool-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-ai-api-openapi.yml
- filename: multi-upload-tool-com-analytics-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Analytics API
  slug: multi-upload-tool-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-analytics-api-openapi.yml
- filename: multi-upload-tool-com-domains-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Domains API
  slug: multi-upload-tool-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-domains-api-openapi.yml
- filename: multi-upload-tool-com-limits-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Limits API
  slug: multi-upload-tool-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-limits-api-openapi.yml
- filename: multi-upload-tool-com-pools-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Pools API
  slug: multi-upload-tool-com-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-pools-api-openapi.yml
- filename: multi-upload-tool-com-short-links-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Short links API
  slug: multi-upload-tool-com-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-short-links-api-openapi.yml
- filename: multi-upload-tool-com-teams-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Teams API
  slug: multi-upload-tool-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-teams-api-openapi.yml
- filename: multi-upload-tool-com-uploads-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Uploads API
  slug: multi-upload-tool-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-uploads-api-openapi.yml
- filename: multi-upload-tool-com-webhooks-api-openapi.yml
  format: yaml
  label: Multi Upload Tool Webhooks API
  slug: multi-upload-tool-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-webhooks-api-openapi.yml
- filename: multi-upload-tool-com-white-label-api-openapi.yml
  format: yaml
  label: Multi Upload Tool White Label API
  slug: multi-upload-tool-com-white-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multi-upload-tool-com/openapi/multi-upload-tool-com-white-label-api-openapi.yml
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
  dnssec_validated: false
  domain: multi-upload-tool.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 03:45:46 2027 GMT
  host: multi-upload-tool.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:45:46 2027 GMT
  host: docs.multi-upload-tool.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:45:46 2027 GMT
  host: api.multi-upload-tool.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Multi Upload Tool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Multi Upload Tool, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Multi Upload Tool
provider_slug: multi-upload-tool-com
slug: multi-upload-tool-com-domain-security
source_filename: multi-upload-tool-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: multi-upload-tool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:45:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.multi-upload-tool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:45:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.multi-upload-tool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:45:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: multi-upload-tool.com\n  dnssec: true\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/multi-upload-tool-com/security/multi-upload-tool-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- video publishing
- Social Media Scheduling
- Bulk Upload
- Analytics
---
