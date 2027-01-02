---
api_specs:
- filename: bold-penguin-application-forms-api-openapi.yml
  format: yaml
  label: Bold Penguin Application Forms API
  slug: bold-penguin-application-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-application-forms-api-openapi.yml
- filename: bold-penguin-attachments-api-openapi.yml
  format: yaml
  label: Bold Penguin Attachments API
  slug: bold-penguin-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-attachments-api-openapi.yml
- filename: bold-penguin-auth-api-openapi.yml
  format: yaml
  label: Bold Penguin Auth API
  slug: bold-penguin-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-auth-api-openapi.yml
- filename: bold-penguin-exchange-application-forms-api-openapi.yml
  format: yaml
  label: Bold Penguin Exchange Application Forms API
  slug: bold-penguin-exchange-application-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-exchange-application-forms-api-openapi.yml
- filename: bold-penguin-invocations-api-openapi.yml
  format: yaml
  label: Bold Penguin Invocations API
  slug: bold-penguin-invocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-invocations-api-openapi.yml
- filename: bold-penguin-leads-api-openapi.yml
  format: yaml
  label: Bold Penguin Leads API
  slug: bold-penguin-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-leads-api-openapi.yml
- filename: bold-penguin-market-recommendation-api-openapi.yml
  format: yaml
  label: Bold Penguin Market Recommendation API
  slug: bold-penguin-market-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-market-recommendation-api-openapi.yml
- filename: bold-penguin-prospects-api-openapi.yml
  format: yaml
  label: Bold Penguin Prospects API
  slug: bold-penguin-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-prospects-api-openapi.yml
- filename: bold-penguin-quote-requests-api-openapi.yml
  format: yaml
  label: Bold Penguin Quote Requests API
  slug: bold-penguin-quote-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-quote-requests-api-openapi.yml
- filename: bold-penguin-tenants-api-openapi.yml
  format: yaml
  label: Bold Penguin Tenants API
  slug: bold-penguin-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-tenants-api-openapi.yml
- filename: bold-penguin-token-api-openapi.yml
  format: yaml
  label: Bold Penguin Token API
  slug: bold-penguin-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-penguin/openapi/bold-penguin-token-api-openapi.yml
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
  domain: boldpenguin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 18 11:47:43 2027 GMT
  host: boldpenguin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 31 11:39:43 2027 GMT
  host: developers.boldpenguin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 31 11:39:43 2027 GMT
  host: partner-engine.boldpenguin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bold Penguin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bold Penguin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bold Penguin
provider_slug: bold-penguin
slug: bold-penguin-domain-security
source_filename: bold-penguin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boldpenguin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:47:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.boldpenguin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 11:39:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partner-engine.boldpenguin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 11:39:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: boldpenguin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bold-penguin/security/bold-penguin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Insurance
- Platform
- Commercial
- Artificial Intelligence
---
