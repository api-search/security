---
api_specs:
- filename: amazon-mediaconvert-certificates-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Certificates API
  slug: amazon-mediaconvert-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-certificates-api-openapi.yml
- filename: amazon-mediaconvert-endpoints-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Endpoints API
  slug: amazon-mediaconvert-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-endpoints-api-openapi.yml
- filename: amazon-mediaconvert-jobs-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Jobs API
  slug: amazon-mediaconvert-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-jobs-api-openapi.yml
- filename: amazon-mediaconvert-policy-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Policy API
  slug: amazon-mediaconvert-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-policy-api-openapi.yml
- filename: amazon-mediaconvert-presets-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Presets API
  slug: amazon-mediaconvert-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-presets-api-openapi.yml
- filename: amazon-mediaconvert-queues-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Queues API
  slug: amazon-mediaconvert-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-queues-api-openapi.yml
- filename: amazon-mediaconvert-tags-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Tags API
  slug: amazon-mediaconvert-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-tags-api-openapi.yml
- filename: amazon-mediaconvert-job-templates-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Job Templates API
  slug: amazon-mediaconvert-job-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-job-templates-api-openapi.yml
- filename: amazon-mediaconvert-operations-api-openapi.yml
  format: yaml
  label: Amazon MediaConvert Mediaconvert Operations API
  slug: amazon-mediaconvert-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-mediaconvert/openapi/amazon-mediaconvert-operations-api-openapi.yml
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
name: Amazon MediaConvert Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon MediaConvert, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon MediaConvert
provider_slug: amazon-mediaconvert
slug: amazon-mediaconvert-domain-security
source_filename: amazon-mediaconvert-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-mediaconvert/security/amazon-mediaconvert-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Broadcasting
- Media Processing
- Media
---
