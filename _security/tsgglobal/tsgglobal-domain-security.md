---
api_specs:
- filename: tsgglobal-administration-api-openapi.yml
  format: yaml
  label: TSG Global Administration API
  slug: tsgglobal-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-administration-api-openapi.yml
- filename: tsgglobal-brands-api-openapi.yml
  format: yaml
  label: TSG Global Brands API
  slug: tsgglobal-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-brands-api-openapi.yml
- filename: tsgglobal-business-applications-api-openapi.yml
  format: yaml
  label: TSG Global Business applications API
  slug: tsgglobal-business-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-applications-api-openapi.yml
- filename: tsgglobal-business-questions-api-openapi.yml
  format: yaml
  label: TSG Global Business questions API
  slug: tsgglobal-business-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-business-questions-api-openapi.yml
- filename: tsgglobal-campaigns-api-openapi.yml
  format: yaml
  label: TSG Global Campaigns API
  slug: tsgglobal-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-campaigns-api-openapi.yml
- filename: tsgglobal-getting-started-api-openapi.yml
  format: yaml
  label: TSG Global Getting started API
  slug: tsgglobal-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-getting-started-api-openapi.yml
- filename: tsgglobal-guided-intake-api-openapi.yml
  format: yaml
  label: TSG Global Guided intake API
  slug: tsgglobal-guided-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-guided-intake-api-openapi.yml
- filename: tsgglobal-mms-api-openapi.yml
  format: yaml
  label: TSG Global MMS API
  slug: tsgglobal-mms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-api-openapi.yml
- filename: tsgglobal-mms-templates-api-openapi.yml
  format: yaml
  label: TSG Global MMS templates API
  slug: tsgglobal-mms-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-mms-templates-api-openapi.yml
- filename: tsgglobal-number-configuration-api-openapi.yml
  format: yaml
  label: TSG Global Number configuration API
  slug: tsgglobal-number-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-configuration-api-openapi.yml
- filename: tsgglobal-number-pools-api-openapi.yml
  format: yaml
  label: TSG Global Number pools API
  slug: tsgglobal-number-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-number-pools-api-openapi.yml
- filename: tsgglobal-partner-assessment-api-openapi.yml
  format: yaml
  label: TSG Global Partner assessment API
  slug: tsgglobal-partner-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-partner-assessment-api-openapi.yml
- filename: tsgglobal-registrations-api-openapi.yml
  format: yaml
  label: TSG Global Registrations API
  slug: tsgglobal-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-registrations-api-openapi.yml
- filename: tsgglobal-sms-api-openapi.yml
  format: yaml
  label: TSG Global SMS API
  slug: tsgglobal-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsgglobal/openapi/tsgglobal-sms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tsgglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 20 01:07:40 2027 GMT
  host: www.tsgglobal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TSG Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TSG Global, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TSG Global
provider_slug: tsgglobal
slug: tsgglobal-domain-security
source_filename: tsgglobal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tsgglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 01:07:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tsgglobal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tsgglobal/security/tsgglobal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- SMS
- MMS
- Voice
- Phone Numbers
- 10DLC
- Messaging Compliance
- CPaaS
---
