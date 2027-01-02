---
api_specs:
- filename: applovin-ad-units-api-openapi.yml
  format: yaml
  label: AppLovin Ad Units API
  slug: applovin-ad-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-ad-units-api-openapi.yml
- filename: applovin-asset-reporting-api-openapi.yml
  format: yaml
  label: AppLovin Asset Reporting API
  slug: applovin-asset-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-asset-reporting-api-openapi.yml
- filename: applovin-assets-api-openapi.yml
  format: yaml
  label: AppLovin Assets API
  slug: applovin-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-assets-api-openapi.yml
- filename: applovin-campaigns-api-openapi.yml
  format: yaml
  label: AppLovin Campaigns API
  slug: applovin-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-campaigns-api-openapi.yml
- filename: applovin-conversion-events-api-openapi.yml
  format: yaml
  label: AppLovin Conversion Events API
  slug: applovin-conversion-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-conversion-events-api-openapi.yml
- filename: applovin-creative-sets-api-openapi.yml
  format: yaml
  label: AppLovin Creative Sets API
  slug: applovin-creative-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-creative-sets-api-openapi.yml
- filename: applovin-experiments-api-openapi.yml
  format: yaml
  label: AppLovin Experiments API
  slug: applovin-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-experiments-api-openapi.yml
- filename: applovin-growth-reporting-api-openapi.yml
  format: yaml
  label: AppLovin Growth Reporting API
  slug: applovin-growth-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-growth-reporting-api-openapi.yml
- filename: applovin-revenue-reporting-api-openapi.yml
  format: yaml
  label: AppLovin Revenue Reporting API
  slug: applovin-revenue-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-revenue-reporting-api-openapi.yml
- filename: applovin-test-devices-api-openapi.yml
  format: yaml
  label: AppLovin Test Devices API
  slug: applovin-test-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-test-devices-api-openapi.yml
- filename: applovin-waterfalls-api-openapi.yml
  format: yaml
  label: AppLovin Waterfalls API
  slug: applovin-waterfalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applovin/openapi/applovin-waterfalls-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: applovin.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb  5 19:53:38 2027 GMT
  host: www.applovin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 03:53:28 2027 GMT
  host: support.applovin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:25:35 2027 GMT
  host: o.applovin.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AppLovin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppLovin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AppLovin
provider_slug: applovin
slug: applovin-domain-security
source_filename: applovin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.applovin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:53:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.applovin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 03:53:28 2027 GMT\n  hsts: false\n- host: o.applovin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:25:35 2027 GMT\n  hsts: null\ndomains:\n- domain: applovin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applovin/security/applovin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Mobile
- AdTech
- App Monetization
- Mediation
- User Acquisition
- Marketing Technology
- Conversion Tracking
---
