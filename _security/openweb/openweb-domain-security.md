---
api_specs:
- filename: openweb-export-api-openapi.yml
  format: yaml
  label: OpenWeb Export API
  slug: openweb-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-export-api-openapi.yml
- filename: openweb-top-comments-api-openapi.yml
  format: yaml
  label: OpenWeb top comments API
  slug: openweb-top-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-top-comments-api-openapi.yml
- filename: openweb-trending-articles-api-openapi.yml
  format: yaml
  label: OpenWeb trending articles API
  slug: openweb-trending-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-trending-articles-api-openapi.yml
- filename: openweb-article-api-openapi.yml
  format: yaml
  label: OpenWeb Article API
  slug: openweb-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-article-api-openapi.yml
- filename: openweb-comment-api-openapi.yml
  format: yaml
  label: OpenWeb Comment API
  slug: openweb-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-comment-api-openapi.yml
- filename: openweb-live-blog-api-openapi.yml
  format: yaml
  label: OpenWeb live blog API
  slug: openweb-live-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-live-blog-api-openapi.yml
- filename: openweb-moderation-policy-api-openapi.yml
  format: yaml
  label: OpenWeb moderation policy API
  slug: openweb-moderation-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-moderation-policy-api-openapi.yml
- filename: openweb-score-and-reviews-api-openapi.yml
  format: yaml
  label: OpenWeb score and reviews API
  slug: openweb-score-and-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-score-and-reviews-api-openapi.yml
- filename: openweb-sso-api-openapi.yml
  format: yaml
  label: OpenWeb SSO API
  slug: openweb-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-sso-api-openapi.yml
- filename: openweb-token-api-openapi.yml
  format: yaml
  label: OpenWeb Token API
  slug: openweb-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openweb/openapi/openweb-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openweb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 27 20:20:57 2027 GMT
  host: www.openweb.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 17:19:35 2027 GMT
  host: developers.openweb.com
  hsts: null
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
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.openweb.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenWeb Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenWeb, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenWeb
provider_slug: openweb
slug: openweb-domain-security
source_filename: openweb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:20:57 2027 GMT\n  hsts: false\n- host: developers.openweb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:19:35 2027 GMT\n  hsts: null\n- host: api.openweb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: openweb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openweb/security/openweb-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Community
- Comments
- Audience Engagement
- Publishing
- Media
- Moderation
- Identity
- SSO
- Webhook
---
