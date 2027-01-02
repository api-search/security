---
api_specs:
- filename: wepost247-com-account-api-openapi.yml
  format: yaml
  label: WePost247 Account API
  slug: wepost247-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-account-api-openapi.yml
- filename: wepost247-com-after-publishing-api-openapi.yml
  format: yaml
  label: WePost247 After publishing API
  slug: wepost247-com-after-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-after-publishing-api-openapi.yml
- filename: wepost247-com-connect-api-openapi.yml
  format: yaml
  label: WePost247 Connect API
  slug: wepost247-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-connect-api-openapi.yml
- filename: wepost247-com-drafts-api-openapi.yml
  format: yaml
  label: WePost247 Drafts API
  slug: wepost247-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-drafts-api-openapi.yml
- filename: wepost247-com-posting-api-openapi.yml
  format: yaml
  label: WePost247 Posting API
  slug: wepost247-com-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-posting-api-openapi.yml
- filename: wepost247-com-profiles-api-openapi.yml
  format: yaml
  label: WePost247 Profiles API
  slug: wepost247-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-profiles-api-openapi.yml
- filename: wepost247-com-scheduling-api-openapi.yml
  format: yaml
  label: WePost247 Scheduling API
  slug: wepost247-com-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-scheduling-api-openapi.yml
- filename: wepost247-com-teams-api-openapi.yml
  format: yaml
  label: WePost247 Teams API
  slug: wepost247-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-teams-api-openapi.yml
- filename: wepost247-com-webhooks-api-openapi.yml
  format: yaml
  label: WePost247 Webhooks API
  slug: wepost247-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wepost247-com/openapi/wepost247-com-webhooks-api-openapi.yml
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
  domain: wepost247.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 09:07:31 2027 GMT
  host: wepost247.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WePost247 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WePost247, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WePost247
provider_slug: wepost247-com
slug: wepost247-com-domain-security
source_filename: wepost247-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wepost247.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:07:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wepost247.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wepost247-com/security/wepost247-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Publishing
- Scheduling
- Content
- Webhook
- MCP
- Automation
- Posting
---
