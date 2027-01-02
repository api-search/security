---
api_specs:
- filename: amazon-application-migration-service-applications-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Applications API
  slug: amazon-application-migration-service-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-applications-api-openapi.yml
- filename: amazon-application-migration-service-exports-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Exports API
  slug: amazon-application-migration-service-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-exports-api-openapi.yml
- filename: amazon-application-migration-service-jobs-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Jobs API
  slug: amazon-application-migration-service-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-jobs-api-openapi.yml
- filename: amazon-application-migration-service-launch-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Launch API
  slug: amazon-application-migration-service-launch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-launch-api-openapi.yml
- filename: amazon-application-migration-service-lifecycle-hooks-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Lifecycle Hooks API
  slug: amazon-application-migration-service-lifecycle-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-lifecycle-hooks-api-openapi.yml
- filename: amazon-application-migration-service-replication-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Replication API
  slug: amazon-application-migration-service-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-replication-api-openapi.yml
- filename: amazon-application-migration-service-source-servers-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Source Servers API
  slug: amazon-application-migration-service-source-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-source-servers-api-openapi.yml
- filename: amazon-application-migration-service-tags-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Tags API
  slug: amazon-application-migration-service-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-tags-api-openapi.yml
- filename: amazon-application-migration-service-vcenter-clients-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Vcenter Clients API
  slug: amazon-application-migration-service-vcenter-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-vcenter-clients-api-openapi.yml
- filename: amazon-application-migration-service-waves-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Waves API
  slug: amazon-application-migration-service-waves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-waves-api-openapi.yml
- filename: amazon-application-migration-service-network-migration-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Application Migration Service Network Migration API
  slug: amazon-application-migration-service-network-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-network-migration-api-openapi.yml
- filename: amazon-application-migration-service-operations-api-openapi.yml
  format: yaml
  label: Amazon Application Migration Service Application Migration Service Operations API
  slug: amazon-application-migration-service-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-migration-service/openapi/amazon-application-migration-service-operations-api-openapi.yml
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
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: mgn.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon Application Migration Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Application Migration Service, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Application Migration Service
provider_slug: amazon-application-migration-service
slug: amazon-application-migration-service-domain-security
source_filename: amazon-application-migration-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: mgn.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-application-migration-service/security/amazon-application-migration-service-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Application Migration Service
- Migration
- Lift And Shift
- Amazon Web Services
- Cloud Migration
---
