---
api_specs:
- filename: useparagon-actionkit-api-openapi.yml
  format: yaml
  label: Paragon ActionKit API
  slug: useparagon-actionkit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-actionkit-api-openapi.yml
- filename: useparagon-connect-api-openapi.yml
  format: yaml
  label: Paragon Connect API
  slug: useparagon-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-connect-api-openapi.yml
- filename: useparagon-integrations-api-openapi.yml
  format: yaml
  label: Paragon Integrations API
  slug: useparagon-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-integrations-api-openapi.yml
- filename: useparagon-managed-sync-api-openapi.yml
  format: yaml
  label: Paragon Managed Sync API
  slug: useparagon-managed-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-managed-sync-api-openapi.yml
- filename: useparagon-permissions-api-openapi.yml
  format: yaml
  label: Paragon Permissions API
  slug: useparagon-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-permissions-api-openapi.yml
- filename: useparagon-proxy-api-openapi.yml
  format: yaml
  label: Paragon Proxy API
  slug: useparagon-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-proxy-api-openapi.yml
- filename: useparagon-users-api-openapi.yml
  format: yaml
  label: Paragon Users API
  slug: useparagon-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-users-api-openapi.yml
- filename: useparagon-workflows-api-openapi.yml
  format: yaml
  label: Paragon Workflows API
  slug: useparagon-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useparagon/openapi/useparagon-workflows-api-openapi.yml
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
  domain: useparagon.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.useparagon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 03:28:24 2027 GMT
  host: docs.useparagon.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 09:48:59 2027 GMT
  host: zeus.useparagon.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Paragon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paragon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Paragon
provider_slug: useparagon
slug: useparagon-domain-security
source_filename: useparagon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useparagon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.useparagon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 03:28:24 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: zeus.useparagon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:48:59 2027 GMT\n  hsts: null\ndomains:\n- domain: useparagon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n\
  \  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useparagon/security/useparagon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Integration
- iPaaS
- Embedded Integrations
- Workflows
- Action Kit
- Managed Sync
- AI Agents
---
