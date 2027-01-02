---
api_specs:
- filename: department-of-the-treasury-auctions-api-openapi.yml
  format: yaml
  label: Department of the Treasury Auctions API
  slug: department-of-the-treasury-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-auctions-api-openapi.yml
- filename: department-of-the-treasury-debt-api-openapi.yml
  format: yaml
  label: Department of the Treasury Debt API
  slug: department-of-the-treasury-debt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-debt-api-openapi.yml
- filename: department-of-the-treasury-exchange-rates-api-openapi.yml
  format: yaml
  label: Department of the Treasury Exchange Rates API
  slug: department-of-the-treasury-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-exchange-rates-api-openapi.yml
- filename: department-of-the-treasury-interest-rates-api-openapi.yml
  format: yaml
  label: Department of the Treasury Interest Rates API
  slug: department-of-the-treasury-interest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-interest-rates-api-openapi.yml
- filename: department-of-the-treasury-sanctions-lists-api-openapi.yml
  format: yaml
  label: Department of the Treasury Sanctions Lists API
  slug: department-of-the-treasury-sanctions-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-sanctions-lists-api-openapi.yml
- filename: department-of-the-treasury-search-api-openapi.yml
  format: yaml
  label: Department of the Treasury Search API
  slug: department-of-the-treasury-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-search-api-openapi.yml
- filename: department-of-the-treasury-spending-api-openapi.yml
  format: yaml
  label: Department of the Treasury Spending API
  slug: department-of-the-treasury-spending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-spending-api-openapi.yml
- filename: department-of-the-treasury-treasury-operations-api-openapi.yml
  format: yaml
  label: Department of the Treasury Operations API
  slug: department-of-the-treasury-treasury-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-treasury-operations-api-openapi.yml
- filename: department-of-the-treasury-entity-management-controller-api-openapi.yml
  format: yaml
  label: Department of the Treasury Entity Management Controller API
  slug: department-of-the-treasury-entity-management-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-entity-management-controller-api-openapi.yml
- filename: department-of-the-treasury-entity-management-controller-v-2-api-openapi.yml
  format: yaml
  label: Department of the Treasury Entity Management Controller V 2 API
  slug: department-of-the-treasury-entity-management-controller-v-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-entity-management-controller-v-2-api-openapi.yml
- filename: department-of-the-treasury-entity-management-controller-v-3-api-openapi.yml
  format: yaml
  label: Department of the Treasury Entity Management Controller V 3 API
  slug: department-of-the-treasury-entity-management-controller-v-3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-entity-management-controller-v-3-api-openapi.yml
- filename: department-of-the-treasury-entity-management-controller-v-4-api-openapi.yml
  format: yaml
  label: Department of the Treasury Entity Management Controller V 4 API
  slug: department-of-the-treasury-entity-management-controller-v-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-entity-management-controller-v-4-api-openapi.yml
- filename: department-of-the-treasury-entity-management-extract-controller-api-openapi.yml
  format: yaml
  label: Department of the Treasury Entity Management Extract Controller API
  slug: department-of-the-treasury-entity-management-extract-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/department-of-the-treasury/openapi/department-of-the-treasury-entity-management-extract-controller-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: treasury.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: treasurydirect.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 15:02:59 2027 GMT
  host: www.treasury.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 21:23:11 2027 GMT
  host: home.treasury.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.treasurydirect.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Department of the Treasury Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Department of the Treasury, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Department of the Treasury
provider_slug: department-of-the-treasury
slug: department-of-the-treasury-domain-security
source_filename: department-of-the-treasury-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.treasury.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:02:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: home.treasury.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 21:23:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.treasurydirect.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: treasury.gov\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - apple\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: treasurydirect.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/department-of-the-treasury/security/department-of-the-treasury-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Finance
- Debt
- Sanctions
---
