---
api_specs:
- filename: amazon-glue-databrew-datasets-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Datasets API
  slug: amazon-glue-databrew-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-datasets-api-openapi.yml
- filename: amazon-glue-databrew-jobs-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Jobs API
  slug: amazon-glue-databrew-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-jobs-api-openapi.yml
- filename: amazon-glue-databrew-projects-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Projects API
  slug: amazon-glue-databrew-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-projects-api-openapi.yml
- filename: amazon-glue-databrew-recipes-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Recipes API
  slug: amazon-glue-databrew-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-recipes-api-openapi.yml
- filename: amazon-glue-databrew-rulesets-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Rulesets API
  slug: amazon-glue-databrew-rulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-rulesets-api-openapi.yml
- filename: amazon-glue-databrew-schedules-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Schedules API
  slug: amazon-glue-databrew-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-schedules-api-openapi.yml
- filename: amazon-glue-databrew-tags-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Tags API
  slug: amazon-glue-databrew-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-tags-api-openapi.yml
- filename: amazon-glue-databrew-recipeversions-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Recipe Versions API
  slug: amazon-glue-databrew-recipeversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-recipeversions-api-openapi.yml
- filename: amazon-glue-databrew-profile-jobs-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Profile Jobs API
  slug: amazon-glue-databrew-profile-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-profile-jobs-api-openapi.yml
- filename: amazon-glue-databrew-recipe-jobs-api-openapi.yml
  format: yaml
  label: Amazon Glue DataBrew Recipe Jobs API
  slug: amazon-glue-databrew-recipe-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-glue-databrew/openapi/amazon-glue-databrew-recipe-jobs-api-openapi.yml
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
- host: databrew.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Glue DataBrew Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Glue DataBrew, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Glue DataBrew
provider_slug: amazon-glue-databrew
slug: amazon-glue-databrew-domain-security
source_filename: amazon-glue-databrew-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: databrew.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-glue-databrew/security/amazon-glue-databrew-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Data Analytics
- Data Preparation
- ETL
- Machine Learning
---
