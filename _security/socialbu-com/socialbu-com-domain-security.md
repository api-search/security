---
api_specs:
- filename: socialbu-com-accounts-api-openapi.yml
  format: yaml
  label: SocialBu Accounts API
  slug: socialbu-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-accounts-api-openapi.yml
- filename: socialbu-com-advocacy-api-openapi.yml
  format: yaml
  label: SocialBu Advocacy API
  slug: socialbu-com-advocacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-advocacy-api-openapi.yml
- filename: socialbu-com-ai-tools-api-openapi.yml
  format: yaml
  label: SocialBu AI Tools API
  slug: socialbu-com-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-ai-tools-api-openapi.yml
- filename: socialbu-com-authentication-api-openapi.yml
  format: yaml
  label: SocialBu Authentication API
  slug: socialbu-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-authentication-api-openapi.yml
- filename: socialbu-com-content-generation-api-openapi.yml
  format: yaml
  label: SocialBu Content Generation API
  slug: socialbu-com-content-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-content-generation-api-openapi.yml
- filename: socialbu-com-curation-api-openapi.yml
  format: yaml
  label: SocialBu Curation API
  slug: socialbu-com-curation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-curation-api-openapi.yml
- filename: socialbu-com-insights-api-openapi.yml
  format: yaml
  label: SocialBu Insights API
  slug: socialbu-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-insights-api-openapi.yml
- filename: socialbu-com-media-upload-api-openapi.yml
  format: yaml
  label: SocialBu Media Upload API
  slug: socialbu-com-media-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-media-upload-api-openapi.yml
- filename: socialbu-com-notifications-api-openapi.yml
  format: yaml
  label: SocialBu Notifications API
  slug: socialbu-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-notifications-api-openapi.yml
- filename: socialbu-com-posts-api-openapi.yml
  format: yaml
  label: SocialBu Posts API
  slug: socialbu-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-posts-api-openapi.yml
- filename: socialbu-com-queues-api-openapi.yml
  format: yaml
  label: SocialBu Queues API
  slug: socialbu-com-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-queues-api-openapi.yml
- filename: socialbu-com-social-inbox-api-openapi.yml
  format: yaml
  label: SocialBu Social Inbox API
  slug: socialbu-com-social-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-social-inbox-api-openapi.yml
- filename: socialbu-com-social-listening-api-openapi.yml
  format: yaml
  label: SocialBu Social Listening API
  slug: socialbu-com-social-listening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-social-listening-api-openapi.yml
- filename: socialbu-com-tags-api-openapi.yml
  format: yaml
  label: SocialBu Tags API
  slug: socialbu-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-tags-api-openapi.yml
- filename: socialbu-com-team-api-openapi.yml
  format: yaml
  label: SocialBu Team API
  slug: socialbu-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-team-api-openapi.yml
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
  domain: socialbu.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 13 12:37:24 2027 GMT
  host: socialbu.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SocialBu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialBu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SocialBu
provider_slug: socialbu-com
slug: socialbu-com-domain-security
source_filename: socialbu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialbu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:37:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socialbu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialbu-com/security/socialbu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Management
- Artificial Intelligence
- Scheduling
- Team Collaboration
- Analytics
- Automation
---
