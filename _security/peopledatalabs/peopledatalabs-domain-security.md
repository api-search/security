---
api_specs:
- filename: peopledatalabs-autocomplete-api-openapi.yml
  format: yaml
  label: People Data Labs Autocomplete API
  slug: peopledatalabs-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-autocomplete-api-openapi.yml
- filename: peopledatalabs-cleaner-endpoints-api-openapi.yml
  format: yaml
  label: People Data Labs Cleaner Endpoints API
  slug: peopledatalabs-cleaner-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-cleaner-endpoints-api-openapi.yml
- filename: peopledatalabs-company-endpoints-api-openapi.yml
  format: yaml
  label: People Data Labs Company Endpoints API
  slug: peopledatalabs-company-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-company-endpoints-api-openapi.yml
- filename: peopledatalabs-ip-enrichment-api-openapi.yml
  format: yaml
  label: People Data Labs IP Enrichment API
  slug: peopledatalabs-ip-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-ip-enrichment-api-openapi.yml
- filename: peopledatalabs-job-title-enrichment-api-openapi.yml
  format: yaml
  label: People Data Labs Job Title Enrichment API
  slug: peopledatalabs-job-title-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-job-title-enrichment-api-openapi.yml
- filename: peopledatalabs-person-endpoints-api-openapi.yml
  format: yaml
  label: People Data Labs Person Endpoints API
  slug: peopledatalabs-person-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-person-endpoints-api-openapi.yml
- filename: peopledatalabs-skill-enrichment-api-openapi.yml
  format: yaml
  label: People Data Labs Skill Enrichment API
  slug: peopledatalabs-skill-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-skill-enrichment-api-openapi.yml
- filename: peopledatalabs-subscription-api-openapi.yml
  format: yaml
  label: People Data Labs Subscription API
  slug: peopledatalabs-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-subscription-api-openapi.yml
- filename: peopledatalabs-company-api-openapi.yml
  format: yaml
  label: People Data Labs Company API
  slug: peopledatalabs-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-company-api-openapi.yml
- filename: peopledatalabs-ip-api-openapi.yml
  format: yaml
  label: People Data Labs IP API
  slug: peopledatalabs-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-ip-api-openapi.yml
- filename: peopledatalabs-jobs-api-openapi.yml
  format: yaml
  label: People Data Labs Jobs API
  slug: peopledatalabs-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-jobs-api-openapi.yml
- filename: peopledatalabs-person-api-openapi.yml
  format: yaml
  label: People Data Labs Person API
  slug: peopledatalabs-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-person-api-openapi.yml
- filename: peopledatalabs-job-title-api-openapi.yml
  format: yaml
  label: People Data Labs Job Title API
  slug: peopledatalabs-job-title-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopledatalabs/openapi/peopledatalabs-job-title-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: peopledatalabs.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Mar  2 19:16:34 2027 GMT
  host: www.peopledatalabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 04:01:14 2027 GMT
  host: dashboard.peopledatalabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 18:06:29 2027 GMT
  host: docs.peopledatalabs.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: People Data Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for People Data Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: People Data Labs
provider_slug: peopledatalabs
slug: peopledatalabs-domain-security
source_filename: peopledatalabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.peopledatalabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:16:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dashboard.peopledatalabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 04:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.peopledatalabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:06:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: peopledatalabs.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peopledatalabs/security/peopledatalabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Enrichment
- Web Intelligence
- Person Data
- Company Data
- B2B Data
- Contact Discovery
- Reference Data
- Firmographics
- Identity Resolution
- A2A
---
