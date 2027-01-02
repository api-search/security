---
api_specs:
- filename: aws-step-functions-state-machines-api-openapi.yml
  format: yaml
  label: AWS Step Functions State Machines API
  slug: aws-step-functions-state-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-state-machines-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-api-openapi.yml
  format: yaml
  label: AWS Step Functions AWS Step Functions API
  slug: aws-step-functions-aws-step-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-createstat-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.CreateStat… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-createstat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-createstat-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-deletestat-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.DeleteStat… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-deletestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-deletestat-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-describest-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.DescribeSt… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-describest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-describest-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-liststatem-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.ListStateM… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-liststatem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-liststatem-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-publishsta-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.PublishSta… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-publishsta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-publishsta-api-openapi.yml
- filename: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-updatestat-api-openapi.yml
  format: yaml
  label: 'AWS Step Functions AWS Step Functions #X Amz Target=AWSStepFunctions.UpdateStat… API'
  slug: aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-updatestat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-aws-step-functions-x-amz-target-awsstepfunctions-updatestat-api-openapi.yml
- filename: aws-step-functions-operations-api-openapi.yml
  format: yaml
  label: AWS Step Functions Step Functions Operations API
  slug: aws-step-functions-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-step-functions/openapi/aws-step-functions-operations-api-openapi.yml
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AWS Step Functions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AWS Step Functions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AWS Step Functions
provider_slug: aws-step-functions
slug: aws-step-functions-domain-security
source_filename: aws-step-functions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aws-step-functions/security/aws-step-functions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- iPaaS
- Orchestration
- Serverless
- Workflows
- State Machines
---
