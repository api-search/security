---
api_specs:
- filename: petexec-authentication-api-openapi.yml
  format: yaml
  label: PetExec Authentication API
  slug: petexec-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-authentication-api-openapi.yml
- filename: petexec-boarding-api-openapi.yml
  format: yaml
  label: PetExec Boarding API
  slug: petexec-boarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-boarding-api-openapi.yml
- filename: petexec-calendar-api-openapi.yml
  format: yaml
  label: PetExec Calendar API
  slug: petexec-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-calendar-api-openapi.yml
- filename: petexec-company-api-openapi.yml
  format: yaml
  label: PetExec Company API
  slug: petexec-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-company-api-openapi.yml
- filename: petexec-credit-cards-api-openapi.yml
  format: yaml
  label: PetExec Credit Cards API
  slug: petexec-credit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-credit-cards-api-openapi.yml
- filename: petexec-daycare-api-openapi.yml
  format: yaml
  label: PetExec Daycare API
  slug: petexec-daycare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-daycare-api-openapi.yml
- filename: petexec-grooming-api-openapi.yml
  format: yaml
  label: PetExec Grooming API
  slug: petexec-grooming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-grooming-api-openapi.yml
- filename: petexec-owners-api-openapi.yml
  format: yaml
  label: PetExec Owners API
  slug: petexec-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-owners-api-openapi.yml
- filename: petexec-pets-api-openapi.yml
  format: yaml
  label: PetExec Pets API
  slug: petexec-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-pets-api-openapi.yml
- filename: petexec-profile-api-openapi.yml
  format: yaml
  label: PetExec Profile API
  slug: petexec-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-profile-api-openapi.yml
- filename: petexec-purchase-history-api-openapi.yml
  format: yaml
  label: PetExec Purchase History API
  slug: petexec-purchase-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-purchase-history-api-openapi.yml
- filename: petexec-reports-api-openapi.yml
  format: yaml
  label: PetExec Reports API
  slug: petexec-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-reports-api-openapi.yml
- filename: petexec-scheduled-services-api-openapi.yml
  format: yaml
  label: PetExec Scheduled Services API
  slug: petexec-scheduled-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-scheduled-services-api-openapi.yml
- filename: petexec-vaccinations-api-openapi.yml
  format: yaml
  label: PetExec Vaccinations API
  slug: petexec-vaccinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petexec/openapi/petexec-vaccinations-api-openapi.yml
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
  domain: petexec.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Jan 25 13:23:40 2027 GMT
  host: www.petexec.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 18:44:54 2027 GMT
  host: secure.petexec.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 07:24:10 2027 GMT
  host: beta.petexec.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PetExec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PetExec, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PetExec
provider_slug: petexec
slug: petexec-domain-security
source_filename: petexec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.petexec.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:23:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: secure.petexec.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:44:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: beta.petexec.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 07:24:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: petexec.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petexec/security/petexec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pet Care
- Boarding
- Daycare
- Grooming
- Training
- Business Management
- Pet Business Software
---
