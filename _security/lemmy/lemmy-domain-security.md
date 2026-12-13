---
api_specs:
- filename: lemmy-account-api-openapi.yml
  format: yaml
  label: Lemmy Account API
  slug: lemmy-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-account-api-openapi.yml
- filename: lemmy-admin-api-openapi.yml
  format: yaml
  label: Lemmy Admin API
  slug: lemmy-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-admin-api-openapi.yml
- filename: lemmy-authentication-api-openapi.yml
  format: yaml
  label: Lemmy Authentication API
  slug: lemmy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-authentication-api-openapi.yml
- filename: lemmy-comment-api-openapi.yml
  format: yaml
  label: Lemmy Comment API
  slug: lemmy-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-comment-api-openapi.yml
- filename: lemmy-community-api-openapi.yml
  format: yaml
  label: Lemmy Community API
  slug: lemmy-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-community-api-openapi.yml
- filename: lemmy-federation-api-openapi.yml
  format: yaml
  label: Lemmy Federation API
  slug: lemmy-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-federation-api-openapi.yml
- filename: lemmy-images-api-openapi.yml
  format: yaml
  label: Lemmy Images API
  slug: lemmy-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-images-api-openapi.yml
- filename: lemmy-notifications-api-openapi.yml
  format: yaml
  label: Lemmy Notifications API
  slug: lemmy-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-notifications-api-openapi.yml
- filename: lemmy-person-api-openapi.yml
  format: yaml
  label: Lemmy Person API
  slug: lemmy-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-person-api-openapi.yml
- filename: lemmy-post-api-openapi.yml
  format: yaml
  label: Lemmy Post API
  slug: lemmy-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-post-api-openapi.yml
- filename: lemmy-private-messages-api-openapi.yml
  format: yaml
  label: Lemmy Private Messages API
  slug: lemmy-private-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-private-messages-api-openapi.yml
- filename: lemmy-reports-api-openapi.yml
  format: yaml
  label: Lemmy Reports API
  slug: lemmy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-reports-api-openapi.yml
- filename: lemmy-search-api-openapi.yml
  format: yaml
  label: Lemmy Search API
  slug: lemmy-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-search-api-openapi.yml
- filename: lemmy-site-api-openapi.yml
  format: yaml
  label: Lemmy Site API
  slug: lemmy-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmy/openapi/lemmy-site-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: join-lemmy.org
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: lemmy.world
  spf: true
hosts:
- cert_expires: Feb  5 19:11:30 2027 GMT
  host: join-lemmy.org
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 04:45:21 2027 GMT
  host: lemmy.world
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lemmy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lemmy, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lemmy
provider_slug: lemmy
slug: lemmy-domain-security
source_filename: lemmy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: join-lemmy.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:11:30 2027 GMT\n  hsts: false\n- host: lemmy.world\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:45:21 2027 GMT\n  hsts: false\ndomains:\n- domain: join-lemmy.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: lemmy.world\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemmy/security/lemmy-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Community
- Federated
- Fediverse
- Link Aggregator
- Open Source
- Social Network
---
