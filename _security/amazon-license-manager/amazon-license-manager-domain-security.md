---
api_specs:
- filename: amazon-license-manager-license-configurations-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Configurations API
  slug: amazon-license-manager-license-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-configurations-api-openapi.yml
- filename: amazon-license-manager-grant-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Grant API
  slug: amazon-license-manager-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-grant-api-openapi.yml
- filename: amazon-license-manager-license-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License API
  slug: amazon-license-manager-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-api-openapi.yml
- filename: amazon-license-manager-license-asset-group-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Asset Group API
  slug: amazon-license-manager-license-asset-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-asset-group-api-openapi.yml
- filename: amazon-license-manager-license-asset-ruleset-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Asset Ruleset API
  slug: amazon-license-manager-license-asset-ruleset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-asset-ruleset-api-openapi.yml
- filename: amazon-license-manager-license-conversion-task-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Conversion Task API
  slug: amazon-license-manager-license-conversion-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-conversion-task-api-openapi.yml
- filename: amazon-license-manager-license-manager-report-generator-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Manager Report Generator API
  slug: amazon-license-manager-license-manager-report-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-manager-report-generator-api-openapi.yml
- filename: amazon-license-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Operations API
  slug: amazon-license-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-operations-api-openapi.yml
- filename: amazon-license-manager-token-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Token API
  slug: amazon-license-manager-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-token-api-openapi.yml
- filename: amazon-license-manager-identity-provider-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Identity Provider API
  slug: amazon-license-manager-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-identity-provider-api-openapi.yml
- filename: amazon-license-manager-license-server-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Server API
  slug: amazon-license-manager-license-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-server-api-openapi.yml
- filename: amazon-license-manager-subscription-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Subscription API
  slug: amazon-license-manager-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-subscription-api-openapi.yml
- filename: amazon-license-manager-user-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager User API
  slug: amazon-license-manager-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-user-api-openapi.yml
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
- host: license-manager.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon License Manager Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon License Manager, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon License Manager
provider_slug: amazon-license-manager
slug: amazon-license-manager-domain-security
source_filename: amazon-license-manager-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: license-manager.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-license-manager/security/amazon-license-manager-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Compliance
- Cost Management
- License Management
- Software Licensing
---
