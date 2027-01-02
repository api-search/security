---
api_specs:
- filename: lingopal-jobs-api-openapi.yml
  format: yaml
  label: Lingopal Jobs API
  slug: lingopal-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-jobs-api-openapi.yml
- filename: lingopal-languages-api-openapi.yml
  format: yaml
  label: Lingopal Languages API
  slug: lingopal-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-languages-api-openapi.yml
- filename: lingopal-job-outputs-api-openapi.yml
  format: yaml
  label: Lingopal Job Outputs API
  slug: lingopal-job-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-job-outputs-api-openapi.yml
- filename: lingopal-job-registration-api-openapi.yml
  format: yaml
  label: Lingopal Job Registration API
  slug: lingopal-job-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-job-registration-api-openapi.yml
- filename: lingopal-job-workflows-api-openapi.yml
  format: yaml
  label: Lingopal Job Workflows API
  slug: lingopal-job-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-job-workflows-api-openapi.yml
- filename: lingopal-storage-api-openapi.yml
  format: yaml
  label: Lingopal Storage API
  slug: lingopal-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-storage-api-openapi.yml
- filename: lingopal-text-translation-api-openapi.yml
  format: yaml
  label: Lingopal Text Translation API
  slug: lingopal-text-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lingopal/openapi/lingopal-text-translation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lingopal.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: lingopal.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: docs.lingopal.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.lingopal.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lingopal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lingopal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lingopal
provider_slug: lingopal
slug: lingopal-domain-security
source_filename: lingopal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lingopal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\n- host: docs.lingopal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\n- host: api.lingopal.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lingopal.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lingopal/security/lingopal-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Frontier Tech
- Artificial Intelligence
- Translation
- Localization
- Speech
- Media
- Broadcasting
- Video
- Subtitles
- Voice Cloning
---
