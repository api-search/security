---
api_specs:
- filename: adsmom-inc-account-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Account API
  slug: adsmom-inc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-account-api-openapi.yml
- filename: adsmom-inc-analytics-google-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · Google API
  slug: adsmom-inc-analytics-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-google-api-openapi.yml
- filename: adsmom-inc-analytics-meta-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · Meta API
  slug: adsmom-inc-analytics-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-meta-api-openapi.yml
- filename: adsmom-inc-analytics-tiktok-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Analytics · TikTok API
  slug: adsmom-inc-analytics-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-analytics-tiktok-api-openapi.yml
- filename: adsmom-inc-explore-google-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · Google Ads API
  slug: adsmom-inc-explore-google-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-google-ads-api-openapi.yml
- filename: adsmom-inc-explore-linkedin-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · LinkedIn Ads API
  slug: adsmom-inc-explore-linkedin-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-linkedin-ads-api-openapi.yml
- filename: adsmom-inc-explore-meta-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · Meta Ads API
  slug: adsmom-inc-explore-meta-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-meta-ads-api-openapi.yml
- filename: adsmom-inc-explore-tiktok-ads-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Explore · TikTok Ads API
  slug: adsmom-inc-explore-tiktok-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-explore-tiktok-ads-api-openapi.yml
- filename: adsmom-inc-insights-google-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Google API
  slug: adsmom-inc-insights-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-google-api-openapi.yml
- filename: adsmom-inc-insights-instagram-organic-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Instagram Organic API
  slug: adsmom-inc-insights-instagram-organic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-instagram-organic-api-openapi.yml
- filename: adsmom-inc-insights-linkedin-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · LinkedIn API
  slug: adsmom-inc-insights-linkedin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-linkedin-api-openapi.yml
- filename: adsmom-inc-insights-meta-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · Meta API
  slug: adsmom-inc-insights-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-meta-api-openapi.yml
- filename: adsmom-inc-insights-tiktok-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · TikTok API
  slug: adsmom-inc-insights-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-tiktok-api-openapi.yml
- filename: adsmom-inc-insights-tiktok-organic-api-openapi.yml
  format: yaml
  label: Adsmom Inc. Insights · TikTok Organic API
  slug: adsmom-inc-insights-tiktok-organic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsmom-inc/openapi/adsmom-inc-insights-tiktok-organic-api-openapi.yml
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
  domain: adsmom.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 09:01:42 2027 GMT
  host: adsmom.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 09:01:42 2027 GMT
  host: api.adsmom.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adsmom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adsmom, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Adsmom
provider_slug: adsmom-inc
slug: adsmom-inc-domain-security
source_filename: adsmom-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adsmom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:01:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.adsmom.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:01:42 2027 GMT\n  hsts: null\ndomains:\n- domain: adsmom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adsmom-inc/security/adsmom-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Ad Intelligence
- Competitive Intelligence
- Marketing
- Artificial Intelligence
- MCP
- Software-as-a-Service
- OpenAPI
- REST
- Analytics
- Social Media
- Agent-Native
---
