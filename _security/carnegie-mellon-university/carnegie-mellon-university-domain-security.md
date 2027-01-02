---
api_specs:
- filename: carnegie-mellon-university-articles-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Articles API
  slug: carnegie-mellon-university-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-articles-api-openapi.yml
- filename: carnegie-mellon-university-covidcast-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Covidcast API
  slug: carnegie-mellon-university-covidcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-covidcast-api-openapi.yml
- filename: carnegie-mellon-university-feeds-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Feeds API
  slug: carnegie-mellon-university-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-feeds-api-openapi.yml
- filename: carnegie-mellon-university-fluview-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Fluview API
  slug: carnegie-mellon-university-fluview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-fluview-api-openapi.yml
- filename: carnegie-mellon-university-forecasts-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Forecasts API
  slug: carnegie-mellon-university-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-forecasts-api-openapi.yml
- filename: carnegie-mellon-university-issues-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Issues API
  slug: carnegie-mellon-university-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-issues-api-openapi.yml
- filename: carnegie-mellon-university-journals-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Journals API
  slug: carnegie-mellon-university-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-journals-api-openapi.yml
- filename: carnegie-mellon-university-meta-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Meta API
  slug: carnegie-mellon-university-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-meta-api-openapi.yml
- filename: carnegie-mellon-university-notes-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Notes API
  slug: carnegie-mellon-university-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-notes-api-openapi.yml
- filename: carnegie-mellon-university-oai-pmh-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Oai Pmh API
  slug: carnegie-mellon-university-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-oai-pmh-api-openapi.yml
- filename: carnegie-mellon-university-preprints-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Preprints API
  slug: carnegie-mellon-university-preprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-preprints-api-openapi.yml
- filename: carnegie-mellon-university-vendors-api-openapi.yml
  format: yaml
  label: Carnegie Mellon University Vendors API
  slug: carnegie-mellon-university-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carnegie-mellon-university/openapi/carnegie-mellon-university-vendors-api-openapi.yml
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
  domain: cmu.edu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: www.cmu.edu
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: login.cmu.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: kilthub.cmu.edu
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Carnegie Mellon University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Carnegie Mellon University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Carnegie Mellon University
provider_slug: carnegie-mellon-university
slug: carnegie-mellon-university-domain-security
source_filename: carnegie-mellon-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cmu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: login.cmu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\n- host: kilthub.cmu.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cmu.edu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/carnegie-mellon-university/security/carnegie-mellon-university-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- United States
- Private Research University
- Research
- Epidemiology
- Public Health
- Cybersecurity
- Vulnerability Disclosure
- Scholarly Publishing
- Institutional Repository
- Identity Federation
- Open Access
- Open Data
---
