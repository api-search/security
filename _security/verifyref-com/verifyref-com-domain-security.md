---
api_specs:
- filename: verifyref-com-account-api-openapi.yml
  format: yaml
  label: Verify Ref Account API
  slug: verifyref-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-account-api-openapi.yml
- filename: verifyref-com-checks-api-openapi.yml
  format: yaml
  label: Verify Ref Checks API
  slug: verifyref-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-checks-api-openapi.yml
- filename: verifyref-com-credits-api-openapi.yml
  format: yaml
  label: Verify Ref Credits API
  slug: verifyref-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-credits-api-openapi.yml
- filename: verifyref-com-jobs-api-openapi.yml
  format: yaml
  label: Verify Ref Jobs API
  slug: verifyref-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-jobs-api-openapi.yml
- filename: verifyref-com-surveys-api-openapi.yml
  format: yaml
  label: Verify Ref Surveys API
  slug: verifyref-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-surveys-api-openapi.yml
- filename: verifyref-com-talent-pool-api-openapi.yml
  format: yaml
  label: Verify Ref Talent pool API
  slug: verifyref-com-talent-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-talent-pool-api-openapi.yml
- filename: verifyref-com-templates-api-openapi.yml
  format: yaml
  label: Verify Ref Templates API
  slug: verifyref-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-templates-api-openapi.yml
- filename: verifyref-com-video-interviews-api-openapi.yml
  format: yaml
  label: Verify Ref Video interviews API
  slug: verifyref-com-video-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-video-interviews-api-openapi.yml
- filename: verifyref-com-webhooks-api-openapi.yml
  format: yaml
  label: Verify Ref Webhooks API
  slug: verifyref-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verifyref.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 10:16:00 2027 GMT
  host: verifyref.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verify Ref Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verify Ref, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Verify Ref
provider_slug: verifyref-com
slug: verifyref-com-domain-security
source_filename: verifyref-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifyref.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:16:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: verifyref.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifyref-com/security/verifyref-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Reference Checking
- Talent Pool
- AI Video Interviews
- Employee Surveys
- HR Software
- Recruitment Agencies
---
