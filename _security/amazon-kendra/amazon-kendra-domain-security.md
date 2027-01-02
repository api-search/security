---
api_specs:
- filename: amazon-kendra-data-sources-api-openapi.yml
  format: yaml
  label: Amazon Kendra Data Sources API
  slug: amazon-kendra-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-data-sources-api-openapi.yml
- filename: amazon-kendra-documents-api-openapi.yml
  format: yaml
  label: Amazon Kendra Documents API
  slug: amazon-kendra-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-documents-api-openapi.yml
- filename: amazon-kendra-experience-api-openapi.yml
  format: yaml
  label: Amazon Kendra Experience API
  slug: amazon-kendra-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-experience-api-openapi.yml
- filename: amazon-kendra-indexes-api-openapi.yml
  format: yaml
  label: Amazon Kendra Indexes API
  slug: amazon-kendra-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-indexes-api-openapi.yml
- filename: amazon-kendra-queries-api-openapi.yml
  format: yaml
  label: Amazon Kendra Queries API
  slug: amazon-kendra-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-queries-api-openapi.yml
- filename: amazon-kendra-query-suggestions-api-openapi.yml
  format: yaml
  label: Amazon Kendra Query Suggestions API
  slug: amazon-kendra-query-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-query-suggestions-api-openapi.yml
- filename: amazon-kendra-thesaurus-api-openapi.yml
  format: yaml
  label: Amazon Kendra Thesaurus API
  slug: amazon-kendra-thesaurus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-thesaurus-api-openapi.yml
- filename: amazon-kendra-faqs-api-openapi.yml
  format: yaml
  label: Amazon Kendra FA Qs API
  slug: amazon-kendra-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-faqs-api-openapi.yml
- filename: amazon-kendra-access-control-configuration-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Access Control Configuration API
  slug: amazon-kendra-access-control-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-access-control-configuration-api-openapi.yml
- filename: amazon-kendra-data-source-sync-job-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Data Source Sync Job API
  slug: amazon-kendra-data-source-sync-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-data-source-sync-job-api-openapi.yml
- filename: amazon-kendra-featured-results-set-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Featured Results Set API
  slug: amazon-kendra-featured-results-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-featured-results-set-api-openapi.yml
- filename: amazon-kendra-operations-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Operations API
  slug: amazon-kendra-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-operations-api-openapi.yml
- filename: amazon-kendra-principal-mapping-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Principal Mapping API
  slug: amazon-kendra-principal-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-principal-mapping-api-openapi.yml
- filename: amazon-kendra-query-suggestions-block-list-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Query Suggestions Block List API
  slug: amazon-kendra-query-suggestions-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-query-suggestions-block-list-api-openapi.yml
- filename: amazon-kendra-rescore-execution-plan-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Rescore Execution Plan API
  slug: amazon-kendra-rescore-execution-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-rescore-execution-plan-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: kendra.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Kendra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Kendra, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Kendra
provider_slug: amazon-kendra
slug: amazon-kendra-domain-security
source_filename: amazon-kendra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: kendra.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n \
  \ - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-kendra/security/amazon-kendra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Amazon Web Services
- Enterprise Search
- Knowledge Management
- Machine Learning
- Natural-Language
- Search
---
