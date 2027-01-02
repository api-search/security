---
api_specs:
- filename: bettercloud-events-api-openapi.yml
  format: yaml
  label: BetterCloud Events API
  slug: bettercloud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettercloud/openapi/bettercloud-events-api-openapi.yml
- filename: bettercloud-groups-api-openapi.yml
  format: yaml
  label: BetterCloud Groups API
  slug: bettercloud-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettercloud/openapi/bettercloud-groups-api-openapi.yml
- filename: bettercloud-integrations-api-openapi.yml
  format: yaml
  label: BetterCloud Integrations API
  slug: bettercloud-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettercloud/openapi/bettercloud-integrations-api-openapi.yml
- filename: bettercloud-users-api-openapi.yml
  format: yaml
  label: BetterCloud Users API
  slug: bettercloud-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettercloud/openapi/bettercloud-users-api-openapi.yml
- filename: bettercloud-workflows-api-openapi.yml
  format: yaml
  label: BetterCloud Workflows API
  slug: bettercloud-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bettercloud/openapi/bettercloud-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: bettercloud.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  2 13:02:11 2027 GMT
  host: www.bettercloud.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  1 13:01:59 2027 GMT
  host: developer.bettercloud.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:21:22 2027 GMT
  host: api.bettercloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BetterCloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BetterCloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BetterCloud
provider_slug: bettercloud
slug: bettercloud-domain-security
source_filename: bettercloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bettercloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:02:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bettercloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:01:59 2027 GMT\n  hsts: false\n- host: api.bettercloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:21:22 2027 GMT\n  hsts: null\ndomains:\n- domain: bettercloud.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 4\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bettercloud/security/bettercloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automation
- Compliance
- Enterprise
- IT Operations
- SaaS Management
- Security
- Workflows
- User Lifecycle
---
