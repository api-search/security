---
api_specs:
- filename: calcfleet-com-ai-api-openapi.yml
  format: yaml
  label: CalcFleet AI API
  slug: calcfleet-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-ai-api-openapi.yml
- filename: calcfleet-com-auto-api-openapi.yml
  format: yaml
  label: CalcFleet Auto API
  slug: calcfleet-com-auto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-auto-api-openapi.yml
- filename: calcfleet-com-business-api-openapi.yml
  format: yaml
  label: CalcFleet Business API
  slug: calcfleet-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-business-api-openapi.yml
- filename: calcfleet-com-cooking-api-openapi.yml
  format: yaml
  label: CalcFleet Cooking API
  slug: calcfleet-com-cooking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-cooking-api-openapi.yml
- filename: calcfleet-com-debt-api-openapi.yml
  format: yaml
  label: CalcFleet Debt API
  slug: calcfleet-com-debt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-debt-api-openapi.yml
- filename: calcfleet-com-fitness-api-openapi.yml
  format: yaml
  label: CalcFleet Fitness API
  slug: calcfleet-com-fitness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-fitness-api-openapi.yml
- filename: calcfleet-com-freelance-api-openapi.yml
  format: yaml
  label: CalcFleet Freelance API
  slug: calcfleet-com-freelance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-freelance-api-openapi.yml
- filename: calcfleet-com-home-api-openapi.yml
  format: yaml
  label: CalcFleet Home API
  slug: calcfleet-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-home-api-openapi.yml
- filename: calcfleet-com-loans-api-openapi.yml
  format: yaml
  label: CalcFleet Loans API
  slug: calcfleet-com-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-loans-api-openapi.yml
- filename: calcfleet-com-mortgage-api-openapi.yml
  format: yaml
  label: CalcFleet Mortgage API
  slug: calcfleet-com-mortgage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-mortgage-api-openapi.yml
- filename: calcfleet-com-pet-api-openapi.yml
  format: yaml
  label: CalcFleet Pet API
  slug: calcfleet-com-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-pet-api-openapi.yml
- filename: calcfleet-com-photography-api-openapi.yml
  format: yaml
  label: CalcFleet Photography API
  slug: calcfleet-com-photography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-photography-api-openapi.yml
- filename: calcfleet-com-pro-api-openapi.yml
  format: yaml
  label: CalcFleet Pro API
  slug: calcfleet-com-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-pro-api-openapi.yml
- filename: calcfleet-com-salary-api-openapi.yml
  format: yaml
  label: CalcFleet Salary API
  slug: calcfleet-com-salary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-salary-api-openapi.yml
- filename: calcfleet-com-savings-api-openapi.yml
  format: yaml
  label: CalcFleet Savings API
  slug: calcfleet-com-savings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-savings-api-openapi.yml
- filename: calcfleet-com-sport-api-openapi.yml
  format: yaml
  label: CalcFleet Sport API
  slug: calcfleet-com-sport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-sport-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: calcfleet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 00:18:07 2027 GMT
  host: calcfleet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CalcFleet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CalcFleet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: CalcFleet
provider_slug: calcfleet-com
slug: calcfleet-com-domain-security
source_filename: calcfleet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calcfleet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:18:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: calcfleet.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calcfleet-com/security/calcfleet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Calculator
- Artificial Intelligence
- VCC
- Free
---
