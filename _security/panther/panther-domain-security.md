---
api_specs:
- filename: panther-alert-api-openapi.yml
  format: yaml
  label: Panther Alert API
  slug: panther-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-alert-api-openapi.yml
- filename: panther-api-token-api-openapi.yml
  format: yaml
  label: Panther api token API
  slug: panther-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-api-token-api-openapi.yml
- filename: panther-aws-cloud-account-api-openapi.yml
  format: yaml
  label: Panther aws cloud account API
  slug: panther-aws-cloud-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-aws-cloud-account-api-openapi.yml
- filename: panther-comment-api-openapi.yml
  format: yaml
  label: Panther Comment API
  slug: panther-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-comment-api-openapi.yml
- filename: panther-contexttag-api-openapi.yml
  format: yaml
  label: Panther Contexttag API
  slug: panther-contexttag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-contexttag-api-openapi.yml
- filename: panther-correlation-rule-api-openapi.yml
  format: yaml
  label: Panther correlation rule API
  slug: panther-correlation-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-correlation-rule-api-openapi.yml
- filename: panther-data-model-api-openapi.yml
  format: yaml
  label: Panther data model API
  slug: panther-data-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-data-model-api-openapi.yml
- filename: panther-gcs-source-api-openapi.yml
  format: yaml
  label: Panther gcs source API
  slug: panther-gcs-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-gcs-source-api-openapi.yml
- filename: panther-global-api-openapi.yml
  format: yaml
  label: Panther Global API
  slug: panther-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-global-api-openapi.yml
- filename: panther-http-source-api-openapi.yml
  format: yaml
  label: Panther http source API
  slug: panther-http-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-http-source-api-openapi.yml
- filename: panther-log-forwarder-source-api-openapi.yml
  format: yaml
  label: Panther log forwarder source API
  slug: panther-log-forwarder-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-log-forwarder-source-api-openapi.yml
- filename: panther-log-source-alarm-api-openapi.yml
  format: yaml
  label: Panther log source alarm API
  slug: panther-log-source-alarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-log-source-alarm-api-openapi.yml
- filename: panther-policy-api-openapi.yml
  format: yaml
  label: Panther Policy API
  slug: panther-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-policy-api-openapi.yml
- filename: panther-pub-sub-source-api-openapi.yml
  format: yaml
  label: Panther pub/sub source API
  slug: panther-pub-sub-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-pub-sub-source-api-openapi.yml
- filename: panther-query-api-openapi.yml
  format: yaml
  label: Panther Query API
  slug: panther-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-query-api-openapi.yml
- filename: panther-role-api-openapi.yml
  format: yaml
  label: Panther Role API
  slug: panther-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-role-api-openapi.yml
- filename: panther-rule-api-openapi.yml
  format: yaml
  label: Panther Rule API
  slug: panther-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-rule-api-openapi.yml
- filename: panther-s3-source-api-openapi.yml
  format: yaml
  label: Panther s3 source API
  slug: panther-s3-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-s3-source-api-openapi.yml
- filename: panther-scheduled-rule-api-openapi.yml
  format: yaml
  label: Panther scheduled rule API
  slug: panther-scheduled-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-scheduled-rule-api-openapi.yml
- filename: panther-simple-rule-api-openapi.yml
  format: yaml
  label: Panther simple rule API
  slug: panther-simple-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-simple-rule-api-openapi.yml
- filename: panther-user-api-openapi.yml
  format: yaml
  label: Panther User API
  slug: panther-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panther/openapi/panther-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: panther.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Feb 28 20:48:52 2027 GMT
  host: www.panther.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 17:14:08 2027 GMT
  host: panther.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 06:56:46 2027 GMT
  host: docs.panther.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Panther Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Panther, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Panther
provider_slug: panther
slug: panther-domain-security
source_filename: panther-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.panther.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:48:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: panther.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:14:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.panther.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 06:56:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: panther.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/panther/security/panther-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- SIEM
- Detection and Response
- Security Operations
- Threat Detection
- Log Management
- Data Lake
- Cloud Security
- Developer Tools
- Artificial Intelligence
- SOC
- Cloud
- Automation
---
