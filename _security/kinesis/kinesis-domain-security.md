---
api_specs:
- filename: kinesis-liststreams-api-openapi.yml
  format: yaml
  label: AWS Kinesis ListStreams API
  slug: kinesis-liststreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-liststreams-api-openapi.yml
- filename: kinesis-amazon-kinesis-analytics-api-openapi.yml
  format: yaml
  label: AWS Kinesis Amazon Kinesis Analytics API
  slug: kinesis-amazon-kinesis-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-amazon-kinesis-analytics-api-openapi.yml
- filename: kinesis-amazon-kinesis-api-openapi.yml
  format: yaml
  label: AWS Kinesis Amazon Kinesis API
  slug: kinesis-amazon-kinesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-amazon-kinesis-api-openapi.yml
- filename: kinesis-amazon-kinesis-firehose-api-openapi.yml
  format: yaml
  label: AWS Kinesis Amazon Kinesis Firehose API
  slug: kinesis-amazon-kinesis-firehose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-amazon-kinesis-firehose-api-openapi.yml
- filename: kinesis-channel-api-openapi.yml
  format: yaml
  label: AWS Kinesis Channel API
  slug: kinesis-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-channel-api-openapi.yml
- filename: kinesis-operations-api-openapi.yml
  format: yaml
  label: AWS Kinesis Operations API
  slug: kinesis-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-operations-api-openapi.yml
- filename: kinesis-resource-policy-api-openapi.yml
  format: yaml
  label: AWS Kinesis Resource Policy API
  slug: kinesis-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-resource-policy-api-openapi.yml
- filename: kinesis-create-stream-api-openapi.yml
  format: yaml
  label: AWS Kinesis Create Stream API
  slug: kinesis-create-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-create-stream-api-openapi.yml
- filename: kinesis-delete-stream-api-openapi.yml
  format: yaml
  label: AWS Kinesis Delete Stream API
  slug: kinesis-delete-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-delete-stream-api-openapi.yml
- filename: kinesis-describe-stream-api-openapi.yml
  format: yaml
  label: AWS Kinesis Describe Stream API
  slug: kinesis-describe-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-describe-stream-api-openapi.yml
- filename: kinesis-list-tags-for-resource-api-openapi.yml
  format: yaml
  label: AWS Kinesis List Tags For Resource API
  slug: kinesis-list-tags-for-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-list-tags-for-resource-api-openapi.yml
- filename: kinesis-list-tags-for-stream-api-openapi.yml
  format: yaml
  label: AWS Kinesis List Tags For Stream API
  slug: kinesis-list-tags-for-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-list-tags-for-stream-api-openapi.yml
- filename: kinesis-tag-resource-api-openapi.yml
  format: yaml
  label: AWS Kinesis Tag Resource API
  slug: kinesis-tag-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-tag-resource-api-openapi.yml
- filename: kinesis-untag-resource-api-openapi.yml
  format: yaml
  label: AWS Kinesis Untag Resource API
  slug: kinesis-untag-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kinesis/openapi/kinesis-untag-resource-api-openapi.yml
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
name: AWS Kinesis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AWS Kinesis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AWS Kinesis
provider_slug: kinesis
slug: kinesis-domain-security
source_filename: kinesis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kinesis/security/kinesis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Apache Flink
- Amazon Web Services
- Big Data
- Data Processing
- Real-Time
- Streaming
- Video
---
