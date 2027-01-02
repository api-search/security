---
api_specs:
- filename: browserstack-accesskey-api-openapi.yml
  format: yaml
  label: BrowserStack AccessKey API
  slug: browserstack-accesskey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-accesskey-api-openapi.yml
- filename: browserstack-browsers-api-openapi.yml
  format: yaml
  label: BrowserStack Browsers API
  slug: browserstack-browsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-browsers-api-openapi.yml
- filename: browserstack-builds-api-openapi.yml
  format: yaml
  label: BrowserStack Builds API
  slug: browserstack-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-builds-api-openapi.yml
- filename: browserstack-plan-api-openapi.yml
  format: yaml
  label: BrowserStack Plan API
  slug: browserstack-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-plan-api-openapi.yml
- filename: browserstack-projects-api-openapi.yml
  format: yaml
  label: BrowserStack Projects API
  slug: browserstack-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-projects-api-openapi.yml
- filename: browserstack-sessions-api-openapi.yml
  format: yaml
  label: BrowserStack Sessions API
  slug: browserstack-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browserstack/openapi/browserstack-sessions-api-openapi.yml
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
  domain: browserstack.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jan  4 23:01:55 2027 GMT
  host: www.browserstack.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: api.browserstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: api-cloud.browserstack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BrowserStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BrowserStack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BrowserStack
provider_slug: browserstack
slug: browserstack-domain-security
source_filename: browserstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.browserstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.browserstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\n- host: api-cloud.browserstack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: browserstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/browserstack/security/browserstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accessibility
- Appium
- Application
- Automation
- CI/CD
- Cross-Browser Testing
- Enterprise
- JavaScript
- Low-Code
- Mobile Testing
- QA
- Regression Testing
- Selenium
- Testing
- Unit Testing
- Visual Testing
---
