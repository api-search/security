---
api_specs:
- filename: amazon-appsync-api-keys-api-openapi.yml
  format: yaml
  label: Amazon AppSync Api Keys API
  slug: amazon-appsync-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-api-keys-api-openapi.yml
- filename: amazon-appsync-data-sources-api-openapi.yml
  format: yaml
  label: Amazon AppSync Data Sources API
  slug: amazon-appsync-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-data-sources-api-openapi.yml
- filename: amazon-appsync-domain-names-api-openapi.yml
  format: yaml
  label: Amazon AppSync Domain Names API
  slug: amazon-appsync-domain-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-domain-names-api-openapi.yml
- filename: amazon-appsync-functions-api-openapi.yml
  format: yaml
  label: Amazon AppSync Functions API
  slug: amazon-appsync-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-functions-api-openapi.yml
- filename: amazon-appsync-graphql-apis-api-openapi.yml
  format: yaml
  label: Amazon AppSync GraphQL APIs API
  slug: amazon-appsync-graphql-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-graphql-apis-api-openapi.yml
- filename: amazon-appsync-resolvers-api-openapi.yml
  format: yaml
  label: Amazon AppSync Resolvers API
  slug: amazon-appsync-resolvers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-resolvers-api-openapi.yml
- filename: amazon-appsync-schema-api-openapi.yml
  format: yaml
  label: Amazon AppSync Schema API
  slug: amazon-appsync-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-schema-api-openapi.yml
- filename: amazon-appsync-tags-api-openapi.yml
  format: yaml
  label: Amazon AppSync Tags API
  slug: amazon-appsync-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-tags-api-openapi.yml
- filename: amazon-appsync-types-api-openapi.yml
  format: yaml
  label: Amazon AppSync Types API
  slug: amazon-appsync-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-types-api-openapi.yml
- filename: amazon-appsync-apicaches-api-openapi.yml
  format: yaml
  label: Amazon AppSync Appsync Apicaches API
  slug: amazon-appsync-apicaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-apicaches-api-openapi.yml
- filename: amazon-appsync-apis-api-openapi.yml
  format: yaml
  label: Amazon AppSync Appsync Apis API
  slug: amazon-appsync-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-apis-api-openapi.yml
- filename: amazon-appsync-channelnamespaces-api-openapi.yml
  format: yaml
  label: Amazon AppSync Appsync Channelnamespaces API
  slug: amazon-appsync-channelnamespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-channelnamespaces-api-openapi.yml
- filename: amazon-appsync-operations-api-openapi.yml
  format: yaml
  label: Amazon AppSync Appsync Operations API
  slug: amazon-appsync-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-operations-api-openapi.yml
- filename: amazon-appsync-sourceapiassociations-api-openapi.yml
  format: yaml
  label: Amazon AppSync Appsync Sourceapiassociations API
  slug: amazon-appsync-sourceapiassociations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appsync/openapi/amazon-appsync-sourceapiassociations-api-openapi.yml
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
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 13:02:19 2027 GMT
  host: appsync.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon AppSync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon AppSync, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon AppSync
provider_slug: amazon-appsync
slug: amazon-appsync-domain-security
source_filename: amazon-appsync-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: appsync.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 13:02:19 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-appsync/security/amazon-appsync-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon AppSync
- GraphQL
- API Management
- Serverless
- Amazon Web Services
---
