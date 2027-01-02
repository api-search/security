---
api_specs:
- filename: amazon-cloudformation-resources-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Resources API
  slug: amazon-cloudformation-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-resources-api-openapi.yml
- filename: amazon-cloudformation-stacks-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Stacks API
  slug: amazon-cloudformation-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-stacks-api-openapi.yml
- filename: amazon-cloudformation-templates-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Templates API
  slug: amazon-cloudformation-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-templates-api-openapi.yml
- filename: amazon-cloudformation-changesets-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Changesets API
  slug: amazon-cloudformation-changesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-changesets-api-openapi.yml
- filename: amazon-cloudformation-generated-template-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Generated Template API
  slug: amazon-cloudformation-generated-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-generated-template-api-openapi.yml
- filename: amazon-cloudformation-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Operations API
  slug: amazon-cloudformation-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-operations-api-openapi.yml
- filename: amazon-cloudformation-resource-scan-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Resource Scan API
  slug: amazon-cloudformation-resource-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-resource-scan-api-openapi.yml
- filename: amazon-cloudformation-stack-instance-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Stack Instance API
  slug: amazon-cloudformation-stack-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-stack-instance-api-openapi.yml
- filename: amazon-cloudformation-stack-refactor-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Stack Refactor API
  slug: amazon-cloudformation-stack-refactor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-stack-refactor-api-openapi.yml
- filename: amazon-cloudformation-stack-set-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Stack Set API
  slug: amazon-cloudformation-stack-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-stack-set-api-openapi.yml
- filename: amazon-cloudformation-stack-set-operation-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Stack Set Operation API
  slug: amazon-cloudformation-stack-set-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-stack-set-operation-api-openapi.yml
- filename: amazon-cloudformation-type-api-openapi.yml
  format: yaml
  label: Amazon CloudFormation Cloudformation Type API
  slug: amazon-cloudformation-type-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudformation/openapi/amazon-cloudformation-type-api-openapi.yml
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
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: cloudformation.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon CloudFormation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon CloudFormation, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon CloudFormation
provider_slug: amazon-cloudformation
slug: amazon-cloudformation-domain-security
source_filename: amazon-cloudformation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: cloudformation.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudformation/security/amazon-cloudformation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- CloudFormation
- Infrastructure as Code
- DevOps
- IaC
---
