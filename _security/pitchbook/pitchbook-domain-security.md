---
api_specs:
- filename: pitchbook-account-information-api-openapi.yml
  format: yaml
  label: PitchBook Account Information API
  slug: pitchbook-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-account-information-api-openapi.yml
- filename: pitchbook-companies-api-openapi.yml
  format: yaml
  label: PitchBook Companies API
  slug: pitchbook-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-companies-api-openapi.yml
- filename: pitchbook-credit-analysis-api-openapi.yml
  format: yaml
  label: PitchBook Credit Analysis API
  slug: pitchbook-credit-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-credit-analysis-api-openapi.yml
- filename: pitchbook-deals-api-openapi.yml
  format: yaml
  label: PitchBook Deals API
  slug: pitchbook-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-deals-api-openapi.yml
- filename: pitchbook-fundamentals-api-openapi.yml
  format: yaml
  label: PitchBook Fundamentals API
  slug: pitchbook-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-fundamentals-api-openapi.yml
- filename: pitchbook-funds-api-openapi.yml
  format: yaml
  label: PitchBook Funds API
  slug: pitchbook-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-funds-api-openapi.yml
- filename: pitchbook-general-api-openapi.yml
  format: yaml
  label: PitchBook General API
  slug: pitchbook-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-general-api-openapi.yml
- filename: pitchbook-investors-api-openapi.yml
  format: yaml
  label: PitchBook Investors API
  slug: pitchbook-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-investors-api-openapi.yml
- filename: pitchbook-limited-partners-api-openapi.yml
  format: yaml
  label: PitchBook Limited Partners API
  slug: pitchbook-limited-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-limited-partners-api-openapi.yml
- filename: pitchbook-patents-api-openapi.yml
  format: yaml
  label: PitchBook Patents API
  slug: pitchbook-patents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-patents-api-openapi.yml
- filename: pitchbook-people-api-openapi.yml
  format: yaml
  label: PitchBook People API
  slug: pitchbook-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-people-api-openapi.yml
- filename: pitchbook-service-providers-api-openapi.yml
  format: yaml
  label: PitchBook Service Providers API
  slug: pitchbook-service-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pitchbook/openapi/pitchbook-service-providers-api-openapi.yml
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
  domain: pitchbook.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb 11 03:18:38 2027 GMT
  host: pitchbook.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 03:08:32 2027 GMT
  host: api.pitchbook.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PitchBook Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PitchBook, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PitchBook
provider_slug: pitchbook
slug: pitchbook-domain-security
source_filename: pitchbook-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pitchbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:18:38 2027 GMT\n  hsts: null\n- host: api.pitchbook.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:08:32 2027 GMT\n  hsts: null\ndomains:\n- domain: pitchbook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pitchbook/security/pitchbook-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Finance
- Private-Market
- Analytics
- Startups
---
