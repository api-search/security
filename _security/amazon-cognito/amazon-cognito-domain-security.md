---
api_specs:
- filename: amazon-cognito-amazon-cognito-identity-api-openapi.yml
  format: yaml
  label: Amazon Cognito Amazon Cognito Identity API
  slug: amazon-cognito-amazon-cognito-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-amazon-cognito-identity-api-openapi.yml
- filename: amazon-cognito-amazon-cognito-identity-provider-api-openapi.yml
  format: yaml
  label: Amazon Cognito Amazon Cognito Identity Provider API
  slug: amazon-cognito-amazon-cognito-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-amazon-cognito-identity-provider-api-openapi.yml
- filename: amazon-cognito-managed-login-branding-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito Managed Login Branding API
  slug: amazon-cognito-managed-login-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-managed-login-branding-api-openapi.yml
- filename: amazon-cognito-operations-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito Operations API
  slug: amazon-cognito-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-operations-api-openapi.yml
- filename: amazon-cognito-term-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito Term API
  slug: amazon-cognito-term-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-term-api-openapi.yml
- filename: amazon-cognito-user-pool-client-secret-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito User Pool Client Secret API
  slug: amazon-cognito-user-pool-client-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-user-pool-client-secret-api-openapi.yml
- filename: amazon-cognito-user-pool-replica-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito User Pool Replica API
  slug: amazon-cognito-user-pool-replica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-user-pool-replica-api-openapi.yml
- filename: amazon-cognito-datasets-api-openapi.yml
  format: yaml
  label: Amazon Cognito Cognito Datasets API
  slug: amazon-cognito-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cognito/openapi/amazon-cognito-datasets-api-openapi.yml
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
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: cognito-identity.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon Cognito Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Cognito, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Cognito
provider_slug: amazon-cognito
slug: amazon-cognito-domain-security
source_filename: amazon-cognito-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: cognito-identity.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-cognito/security/amazon-cognito-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Authentication
- Amazon Web Services
- Identity
- OpenID Connect
- SAML
- User Management
- Federated Identity
- Identity Federation
---
