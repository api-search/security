---
api_specs:
- filename: warmysender-com-campaigns-api-openapi.yml
  format: yaml
  label: WarmySender Campaigns API
  slug: warmysender-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-campaigns-api-openapi.yml
- filename: warmysender-com-enrollments-api-openapi.yml
  format: yaml
  label: WarmySender Enrollments API
  slug: warmysender-com-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-enrollments-api-openapi.yml
- filename: warmysender-com-identity-api-openapi.yml
  format: yaml
  label: WarmySender Identity API
  slug: warmysender-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-identity-api-openapi.yml
- filename: warmysender-com-inbox-api-openapi.yml
  format: yaml
  label: WarmySender Inbox API
  slug: warmysender-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-inbox-api-openapi.yml
- filename: warmysender-com-jobs-api-openapi.yml
  format: yaml
  label: WarmySender Jobs API
  slug: warmysender-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-jobs-api-openapi.yml
- filename: warmysender-com-mailboxes-api-openapi.yml
  format: yaml
  label: WarmySender Mailboxes API
  slug: warmysender-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-mailboxes-api-openapi.yml
- filename: warmysender-com-prospects-api-openapi.yml
  format: yaml
  label: WarmySender Prospects API
  slug: warmysender-com-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-prospects-api-openapi.yml
- filename: warmysender-com-replies-api-openapi.yml
  format: yaml
  label: WarmySender Replies API
  slug: warmysender-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-replies-api-openapi.yml
- filename: warmysender-com-sent-emails-api-openapi.yml
  format: yaml
  label: WarmySender Sent emails API
  slug: warmysender-com-sent-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-sent-emails-api-openapi.yml
- filename: warmysender-com-suppressions-api-openapi.yml
  format: yaml
  label: WarmySender Suppressions API
  slug: warmysender-com-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-suppressions-api-openapi.yml
- filename: warmysender-com-verification-api-openapi.yml
  format: yaml
  label: WarmySender Verification API
  slug: warmysender-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-verification-api-openapi.yml
- filename: warmysender-com-warmup-api-openapi.yml
  format: yaml
  label: WarmySender Warmup API
  slug: warmysender-com-warmup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-warmup-api-openapi.yml
- filename: warmysender-com-webhooks-api-openapi.yml
  format: yaml
  label: WarmySender Webhooks API
  slug: warmysender-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-webhooks-api-openapi.yml
- filename: warmysender-com-workspace-api-openapi.yml
  format: yaml
  label: WarmySender Workspace API
  slug: warmysender-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-workspace-api-openapi.yml
- filename: warmysender-com-linked-in-api-openapi.yml
  format: yaml
  label: WarmySender Linked In API
  slug: warmysender-com-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warmysender-com/openapi/warmysender-com-linked-in-api-openapi.yml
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
  domain: warmysender.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 22 02:50:47 2027 GMT
  host: warmysender.com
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
name: WarmySender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WarmySender, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WarmySender
provider_slug: warmysender-com
slug: warmysender-com-domain-security
source_filename: warmysender-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: warmysender.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:50:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: warmysender.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/warmysender-com/security/warmysender-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Outreach
- B2B
- Marketing
---
