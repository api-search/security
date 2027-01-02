---
anonymous_access: false
api_key_in:
- header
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
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AWS Step Functions Authentication
name_suffix: Authentication
oauth_flows: []
overview: AWS Step Functions secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AWS Step Functions
provider_slug: aws-step-functions
scheme_count: 1
schemes:
- description: Amazon Signature authorization v4
  docs: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html
  in: header
  name: hmac
  notes: 'Docs: "AWS Signature Version 4 (SigV4) is the AWS signing protocol for adding authentication information to AWS API requests." Signing involves creating a canonical request, calculating a signature using AWS credentials, and "Adding this signature to the request as an Authorization header." The docs recommend using an SDK or the AWS CLI, which sign requests with the access keys you provide.'
  parameter: Authorization
  sources:
  - openapi/aws-step-functions-aws-step-functions-api-openapi.yml
  - smithy/sfn-2016-11-23.json
  type: apiKey
slug: aws-step-functions-authentication
source_filename: aws-step-functions-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AWS Step Functions authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html\ndocs: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html\ndocs_pages:\n- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html\n- https://docs.aws.amazon.com/step-functions/latest/dg/auth-and-access-control-sfn.html\n- https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds.html\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  signing: AWS Signature Version 4 (SigV4)\n  authorization: AWS IAM policies\nschemes:\n- name: hmac\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Amazon Signature authorization v4\n  sources:\n  - openapi/aws-step-functions-aws-step-functions-api-openapi.yml\n  - smithy/sfn-2016-11-23.json\n  docs: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html\n  notes: 'Docs: \"AWS Signature Version 4 (SigV4)\
  \ is the AWS signing protocol for adding authentication information to AWS API requests.\" Signing involves creating a canonical request, calculating a signature\n    using AWS credentials, and \"Adding this signature to the request as an Authorization header.\" The docs recommend using an SDK or the AWS CLI, which sign requests with the access keys you provide.'\nauthorization:\n  model: IAM\n  docs: https://docs.aws.amazon.com/step-functions/latest/dg/auth-and-access-control-sfn.html\n  note: IAM administrators control who can be authenticated (signed in) and authorized (have permissions) to use Step Functions resources; state machines also assume an IAM execution role to call integrated\n    services.\noauth2: none documented for the Step Functions API; scopes artifact not applicable\n"
source_yaml_url: https://artifacts.apis.io/aws-step-functions/authentication/aws-step-functions-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Amazon Web Services
- iPaaS
- Orchestration
- Serverless
- Workflows
- State Machines
---
