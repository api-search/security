---
api_specs:
- filename: liberty-mutual-insurance-data-api-openapi.yml
  format: yaml
  label: Liberty Mutual Insurance Data API
  slug: liberty-mutual-insurance-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-mutual-insurance/openapi/liberty-mutual-insurance-data-api-openapi.yml
- filename: liberty-mutual-insurance-policies-api-openapi.yml
  format: yaml
  label: Liberty Mutual Insurance Policies API
  slug: liberty-mutual-insurance-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-mutual-insurance/openapi/liberty-mutual-insurance-policies-api-openapi.yml
- filename: liberty-mutual-insurance-quotes-api-openapi.yml
  format: yaml
  label: Liberty Mutual Insurance Quotes API
  slug: liberty-mutual-insurance-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-mutual-insurance/openapi/liberty-mutual-insurance-quotes-api-openapi.yml
- filename: liberty-mutual-insurance-safety-api-openapi.yml
  format: yaml
  label: Liberty Mutual Insurance Safety API
  slug: liberty-mutual-insurance-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liberty-mutual-insurance/openapi/liberty-mutual-insurance-safety-api-openapi.yml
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
  domain: libertymutual.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: solarialabs.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: www.libertymutual.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: api.libertymutual.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developers.solarialabs.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Liberty Mutual Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liberty Mutual Insurance, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Liberty Mutual Insurance
provider_slug: liberty-mutual-insurance
slug: liberty-mutual-insurance-domain-security
source_filename: liberty-mutual-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.libertymutual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.libertymutual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: null\n- host: developers.solarialabs.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: libertymutual.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: solarialabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liberty-mutual-insurance/security/liberty-mutual-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Casualty
- Commercial Lines
- Insurance
- Personal Lines
- Property
- Renters
- Safety Data
- Fortune 100
- Property and Casualty
---
