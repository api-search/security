---
api_specs:
- filename: appskyline-com-apps-api-openapi.yml
  format: yaml
  label: AppSkyline Apps API
  slug: appskyline-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-apps-api-openapi.yml
- filename: appskyline-com-batch-api-openapi.yml
  format: yaml
  label: AppSkyline Batch API
  slug: appskyline-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-batch-api-openapi.yml
- filename: appskyline-com-google-play-publishing-api-openapi.yml
  format: yaml
  label: AppSkyline Google Play Publishing API
  slug: appskyline-com-google-play-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-google-play-publishing-api-openapi.yml
- filename: appskyline-com-keywords-api-openapi.yml
  format: yaml
  label: AppSkyline Keywords API
  slug: appskyline-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-keywords-api-openapi.yml
- filename: appskyline-com-metadata-api-openapi.yml
  format: yaml
  label: AppSkyline Metadata API
  slug: appskyline-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-metadata-api-openapi.yml
- filename: appskyline-com-review-status-api-openapi.yml
  format: yaml
  label: AppSkyline Review Status API
  slug: appskyline-com-review-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-review-status-api-openapi.yml
- filename: appskyline-com-sandbox-api-openapi.yml
  format: yaml
  label: AppSkyline Sandbox API
  slug: appskyline-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-sandbox-api-openapi.yml
- filename: appskyline-com-stats-api-openapi.yml
  format: yaml
  label: AppSkyline Stats API
  slug: appskyline-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-stats-api-openapi.yml
- filename: appskyline-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: AppSkyline Webhook subscriptions API
  slug: appskyline-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appskyline-com/openapi/appskyline-com-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazontrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appskyline.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:38:37 2027 GMT
  host: appskyline.com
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
- cert_expires: Feb 24 17:38:37 2027 GMT
  host: www.appskyline.com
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
- cert_expires: Feb 24 17:38:37 2027 GMT
  host: api.appskyline.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AppSkyline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppSkyline, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AppSkyline
provider_slug: appskyline-com
slug: appskyline-com-domain-security
source_filename: appskyline-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appskyline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:38:37 2027 GMT\n  hsts: false\n- host: www.appskyline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:38:37 2027 GMT\n  hsts: false\n- host: api.appskyline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:38:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: appskyline.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appskyline-com/security/appskyline-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- App Store Optimization
- Analytics
- Marketing
- Software-as-a-Service
- Developer Tools
- Company
---
