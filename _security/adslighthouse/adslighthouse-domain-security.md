---
api_specs:
- filename: adslighthouse-account-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Account API
  slug: adslighthouse-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-account-api-openapi.yml
- filename: adslighthouse-alerts-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Alerts API
  slug: adslighthouse-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-alerts-api-openapi.yml
- filename: adslighthouse-checks-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Checks API
  slug: adslighthouse-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-checks-api-openapi.yml
- filename: adslighthouse-google-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Google API
  slug: adslighthouse-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-google-api-openapi.yml
- filename: adslighthouse-keywords-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Keywords API
  slug: adslighthouse-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-keywords-api-openapi.yml
- filename: adslighthouse-matching-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Matching API
  slug: adslighthouse-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-matching-api-openapi.yml
- filename: adslighthouse-observations-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Observations API
  slug: adslighthouse-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-observations-api-openapi.yml
- filename: adslighthouse-policy-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Policy API
  slug: adslighthouse-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-policy-api-openapi.yml
- filename: adslighthouse-prices-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Prices API
  slug: adslighthouse-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-prices-api-openapi.yml
- filename: adslighthouse-projects-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Projects API
  slug: adslighthouse-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-projects-api-openapi.yml
- filename: adslighthouse-redirect-chains-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Redirect chains API
  slug: adslighthouse-redirect-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-redirect-chains-api-openapi.yml
- filename: adslighthouse-reports-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Reports API
  slug: adslighthouse-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-reports-api-openapi.yml
- filename: adslighthouse-router-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Router API
  slug: adslighthouse-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-router-api-openapi.yml
- filename: adslighthouse-team-api-openapi.yml
  format: yaml
  label: Ads Lighthouse Team API
  slug: adslighthouse-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adslighthouse/openapi/adslighthouse-team-api-openapi.yml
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
  domain: adslighthouse.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fastgpu.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 16:49:08 2027 GMT
  host: adslighthouse.com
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
- cert_expires: Mar  1 16:19:18 2027 GMT
  host: fastgpu.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ads Lighthouse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ads Lighthouse, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ads Lighthouse
provider_slug: adslighthouse
slug: adslighthouse-domain-security
source_filename: adslighthouse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adslighthouse.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:49:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fastgpu.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:19:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: adslighthouse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: fastgpu.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n\
  \  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adslighthouse/security/adslighthouse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Monitoring
- Brand Protection
---
