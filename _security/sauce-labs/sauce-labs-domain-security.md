---
api_specs:
- filename: sauce-labs-devices-api-openapi.yml
  format: yaml
  label: Sauce Labs Devices API
  slug: sauce-labs-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-devices-api-openapi.yml
- filename: sauce-labs-job-assets-api-openapi.yml
  format: yaml
  label: Sauce Labs Job Assets API
  slug: sauce-labs-job-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-job-assets-api-openapi.yml
- filename: sauce-labs-jobs-api-openapi.yml
  format: yaml
  label: Sauce Labs Jobs API
  slug: sauce-labs-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-jobs-api-openapi.yml
- filename: sauce-labs-platform-api-openapi.yml
  format: yaml
  label: Sauce Labs Platform API
  slug: sauce-labs-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-platform-api-openapi.yml
- filename: sauce-labs-sessions-api-openapi.yml
  format: yaml
  label: Sauce Labs Sessions API
  slug: sauce-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-sessions-api-openapi.yml
- filename: sauce-labs-users-api-openapi.yml
  format: yaml
  label: Sauce Labs Users API
  slug: sauce-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sauce-labs/openapi/sauce-labs-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saucelabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: saucelabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 08:07:08 2027 GMT
  host: docs.saucelabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: api.us-west-1.saucelabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sauce Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sauce Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sauce Labs
provider_slug: sauce-labs
slug: sauce-labs-domain-security
source_filename: sauce-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saucelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: false\n- host: docs.saucelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:07:08 2027 GMT\n  hsts: false\n- host: api.us-west-1.saucelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: saucelabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sauce-labs/security/sauce-labs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Testing
- Cross-Browser Testing
- Mobile Testing
- Real Devices
- Automation
- CI/CD
- Quality Assurance
- Developer Tools
---
