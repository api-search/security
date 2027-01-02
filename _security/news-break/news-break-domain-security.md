---
api_specs:
- filename: news-break-account-billing-api-openapi.yml
  format: yaml
  label: News Break Account Billing API
  slug: news-break-account-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-account-billing-api-openapi.yml
- filename: news-break-ad-account-api-openapi.yml
  format: yaml
  label: News Break Ad Account API
  slug: news-break-ad-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-ad-account-api-openapi.yml
- filename: news-break-ad-api-openapi.yml
  format: yaml
  label: News Break Ad API
  slug: news-break-ad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-ad-api-openapi.yml
- filename: news-break-ad-set-api-openapi.yml
  format: yaml
  label: News Break Ad Set API
  slug: news-break-ad-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-ad-set-api-openapi.yml
- filename: news-break-campaign-api-openapi.yml
  format: yaml
  label: News Break Campaign API
  slug: news-break-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-campaign-api-openapi.yml
- filename: news-break-event-management-api-openapi.yml
  format: yaml
  label: News Break Event Management API
  slug: news-break-event-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-event-management-api-openapi.yml
- filename: news-break-organization-api-openapi.yml
  format: yaml
  label: News Break Organization API
  slug: news-break-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-organization-api-openapi.yml
- filename: news-break-report-api-openapi.yml
  format: yaml
  label: News Break Report API
  slug: news-break-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-report-api-openapi.yml
- filename: news-break-reporting-api-openapi.yml
  format: yaml
  label: News Break Reporting API
  slug: news-break-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/news-break/openapi/news-break-reporting-api-openapi.yml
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
  domain: newsbreak.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.newsbreak.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 23:42:50 2027 GMT
  host: advertising-api.newsbreak.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: business.newsbreak.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: News Break Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for News Break, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: News Break
provider_slug: news-break
slug: news-break-domain-security
source_filename: news-break-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newsbreak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: advertising-api.newsbreak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:42:50 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: business.newsbreak.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: newsbreak.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/news-break/security/news-break-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- AdTech
- News
- Media
- Local News
- Publishing
- Monetization
- Campaign Management
- Reporting
- Analytics
- Content
---
