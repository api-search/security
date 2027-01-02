---
api_specs:
- filename: socialrobot-io-accounts-api-openapi.yml
  format: yaml
  label: SocialRobot Accounts API
  slug: socialrobot-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-accounts-api-openapi.yml
- filename: socialrobot-io-analytics-api-openapi.yml
  format: yaml
  label: SocialRobot Analytics API
  slug: socialrobot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-analytics-api-openapi.yml
- filename: socialrobot-io-media-api-openapi.yml
  format: yaml
  label: SocialRobot Media API
  slug: socialrobot-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-media-api-openapi.yml
- filename: socialrobot-io-pinterest-api-openapi.yml
  format: yaml
  label: SocialRobot Pinterest API
  slug: socialrobot-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-pinterest-api-openapi.yml
- filename: socialrobot-io-posts-api-openapi.yml
  format: yaml
  label: SocialRobot Posts API
  slug: socialrobot-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-posts-api-openapi.yml
- filename: socialrobot-io-schedulers-api-openapi.yml
  format: yaml
  label: SocialRobot Schedulers API
  slug: socialrobot-io-schedulers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-schedulers-api-openapi.yml
- filename: socialrobot-io-tiktok-api-openapi.yml
  format: yaml
  label: SocialRobot Tik Tok API
  slug: socialrobot-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-tiktok-api-openapi.yml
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
  domain: socialrobot.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 20:23:57 2027 GMT
  host: socialrobot.io
  hsts: true
  hsts_max_age: 63072000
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
name: SocialRobot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialRobot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SocialRobot
provider_slug: socialrobot-io
slug: socialrobot-io-domain-security
source_filename: socialrobot-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialrobot.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 20:23:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialrobot.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialrobot-io/security/socialrobot-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Small Business
- Automation
---
