---
api_specs:
- filename: aws-lambda-aliases-api-openapi.yml
  format: yaml
  label: AWS Lambda Aliases API
  slug: aws-lambda-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-aliases-api-openapi.yml
- filename: aws-lambda-concurrency-api-openapi.yml
  format: yaml
  label: AWS Lambda Concurrency API
  slug: aws-lambda-concurrency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-concurrency-api-openapi.yml
- filename: aws-lambda-event-source-mappings-api-openapi.yml
  format: yaml
  label: AWS Lambda Event Source Mappings API
  slug: aws-lambda-event-source-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-event-source-mappings-api-openapi.yml
- filename: aws-lambda-function-url-api-openapi.yml
  format: yaml
  label: AWS Lambda Function URL API
  slug: aws-lambda-function-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-function-url-api-openapi.yml
- filename: aws-lambda-functions-api-openapi.yml
  format: yaml
  label: AWS Lambda Functions API
  slug: aws-lambda-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-functions-api-openapi.yml
- filename: aws-lambda-layers-api-openapi.yml
  format: yaml
  label: AWS Lambda Layers API
  slug: aws-lambda-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-layers-api-openapi.yml
- filename: aws-lambda-tags-api-openapi.yml
  format: yaml
  label: AWS Lambda Tags API
  slug: aws-lambda-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-tags-api-openapi.yml
- filename: aws-lambda-versions-api-openapi.yml
  format: yaml
  label: AWS Lambda Versions API
  slug: aws-lambda-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-versions-api-openapi.yml
- filename: aws-lambda-capacity-providers-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Capacity Providers API
  slug: aws-lambda-capacity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-capacity-providers-api-openapi.yml
- filename: aws-lambda-code-signing-config-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Code Signing Config API
  slug: aws-lambda-code-signing-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-code-signing-config-api-openapi.yml
- filename: aws-lambda-event-invoke-config-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Event Invoke Config API
  slug: aws-lambda-event-invoke-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-event-invoke-config-api-openapi.yml
- filename: aws-lambda-operations-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Operations API
  slug: aws-lambda-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-operations-api-openapi.yml
- filename: aws-lambda-policy-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Policy API
  slug: aws-lambda-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-policy-api-openapi.yml
- filename: aws-lambda-provisioned-concurrency-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Provisioned Concurrency API
  slug: aws-lambda-provisioned-concurrency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-provisioned-concurrency-api-openapi.yml
- filename: aws-lambda-resource-policy-api-openapi.yml
  format: yaml
  label: AWS Lambda Lambda Resource Policy API
  slug: aws-lambda-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-lambda/openapi/aws-lambda-resource-policy-api-openapi.yml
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
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AWS Lambda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AWS Lambda, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AWS Lambda
provider_slug: aws-lambda
slug: aws-lambda-domain-security
source_filename: aws-lambda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aws-lambda/security/aws-lambda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Serverless
- Monitoring
- Observability
- Logging
- Telemetry
- AWS Lambda
---
