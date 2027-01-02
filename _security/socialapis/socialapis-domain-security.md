---
api_specs:
- filename: socialapis-account-api-openapi.yml
  format: yaml
  label: SocialAPIs Account API
  slug: socialapis-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-account-api-openapi.yml
- filename: socialapis-facebook-groups-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Groups API
  slug: socialapis-facebook-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-groups-api-openapi.yml
- filename: socialapis-facebook-marketplace-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Marketplace API
  slug: socialapis-facebook-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-marketplace-api-openapi.yml
- filename: socialapis-facebook-media-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Media API
  slug: socialapis-facebook-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-media-api-openapi.yml
- filename: socialapis-facebook-pages-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Pages API
  slug: socialapis-facebook-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-pages-api-openapi.yml
- filename: socialapis-facebook-posts-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Posts API
  slug: socialapis-facebook-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-posts-api-openapi.yml
- filename: socialapis-facebook-search-api-openapi.yml
  format: yaml
  label: SocialAPIs Facebook Search API
  slug: socialapis-facebook-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-facebook-search-api-openapi.yml
- filename: socialapis-instagram-api-openapi.yml
  format: yaml
  label: SocialAPIs Instagram API
  slug: socialapis-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-instagram-api-openapi.yml
- filename: socialapis-meta-ads-library-api-openapi.yml
  format: yaml
  label: SocialAPIs Meta Ads Library API
  slug: socialapis-meta-ads-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-meta-ads-library-api-openapi.yml
- filename: socialapis-other-api-openapi.yml
  format: yaml
  label: SocialAPIs Other API
  slug: socialapis-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialapis/openapi/socialapis-other-api-openapi.yml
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
  domain: socialapis.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 11:46:44 2027 GMT
  host: socialapis.io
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
- cert_expires: Feb 20 11:46:44 2027 GMT
  host: docs.socialapis.io
  hsts: false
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
- cert_expires: Feb 20 11:46:44 2027 GMT
  host: api.socialapis.io
  hsts: null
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
name: SocialAPIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialAPIs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SocialAPIs
provider_slug: socialapis
slug: socialapis-domain-security
source_filename: socialapis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialapis.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:46:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.socialapis.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:46:44 2027 GMT\n  hsts: false\n- host: api.socialapis.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:46:44 2027 GMT\n  hsts: null\ndomains:\n- domain: socialapis.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  -\
  \ google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialapis/security/socialapis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Data
- Developers
---
