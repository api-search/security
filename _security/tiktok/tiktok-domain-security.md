---
api_specs:
- filename: tiktok-ad-groups-api-openapi.yml
  format: yaml
  label: TikTok Ad Groups API
  slug: tiktok-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-ad-groups-api-openapi.yml
- filename: tiktok-ads-api-openapi.yml
  format: yaml
  label: TikTok Ads API
  slug: tiktok-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-ads-api-openapi.yml
- filename: tiktok-audiences-api-openapi.yml
  format: yaml
  label: TikTok Audiences API
  slug: tiktok-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-audiences-api-openapi.yml
- filename: tiktok-campaigns-api-openapi.yml
  format: yaml
  label: TikTok Campaigns API
  slug: tiktok-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-campaigns-api-openapi.yml
- filename: tiktok-data-portability-api-openapi.yml
  format: yaml
  label: TikTok Data Portability API
  slug: tiktok-data-portability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-data-portability-api-openapi.yml
- filename: tiktok-finance-api-openapi.yml
  format: yaml
  label: TikTok Finance API
  slug: tiktok-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-finance-api-openapi.yml
- filename: tiktok-logistics-api-openapi.yml
  format: yaml
  label: TikTok Logistics API
  slug: tiktok-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-logistics-api-openapi.yml
- filename: tiktok-orders-api-openapi.yml
  format: yaml
  label: TikTok Orders API
  slug: tiktok-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-orders-api-openapi.yml
- filename: tiktok-products-api-openapi.yml
  format: yaml
  label: TikTok Products API
  slug: tiktok-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-products-api-openapi.yml
- filename: tiktok-reporting-api-openapi.yml
  format: yaml
  label: TikTok Reporting API
  slug: tiktok-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-reporting-api-openapi.yml
- filename: tiktok-oauth-api-openapi.yml
  format: yaml
  label: TikTok OAuth API
  slug: tiktok-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-oauth-api-openapi.yml
- filename: tiktok-post-api-openapi.yml
  format: yaml
  label: TikTok Post API
  slug: tiktok-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-post-api-openapi.yml
- filename: tiktok-research-comments-api-openapi.yml
  format: yaml
  label: TikTok Research Comments API
  slug: tiktok-research-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-research-comments-api-openapi.yml
- filename: tiktok-research-social-api-openapi.yml
  format: yaml
  label: TikTok Research Social API
  slug: tiktok-research-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-research-social-api-openapi.yml
- filename: tiktok-research-users-api-openapi.yml
  format: yaml
  label: TikTok Research Users API
  slug: tiktok-research-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-research-users-api-openapi.yml
- filename: tiktok-research-videos-api-openapi.yml
  format: yaml
  label: TikTok Research Videos API
  slug: tiktok-research-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-research-videos-api-openapi.yml
- filename: tiktok-user-api-openapi.yml
  format: yaml
  label: TikTok User API
  slug: tiktok-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-user-api-openapi.yml
- filename: tiktok-video-api-openapi.yml
  format: yaml
  label: TikTok Video API
  slug: tiktok-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiktok/openapi/tiktok-video-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: tiktok.com
  spf: true
hosts:
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: www.tiktok.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: developers.tiktok.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  6 23:59:59 2027 GMT
  host: business-api.tiktok.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TikTok Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TikTok, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TikTok
provider_slug: tiktok
slug: tiktok-domain-security
source_filename: tiktok-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tiktok.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.tiktok.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: null\n- host: business-api.tiktok.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: tiktok.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiktok/security/tiktok-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- TikTok
- Advertising
- Commerce
- Content
- E-Commerce
- Social Media
- Video
---
