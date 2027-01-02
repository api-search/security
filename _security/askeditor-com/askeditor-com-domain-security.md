---
api_specs:
- filename: askeditor-com-estimate-api-openapi.yml
  format: yaml
  label: AskEditor Estimate API
  slug: askeditor-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-estimate-api-openapi.yml
- filename: askeditor-com-recipes-api-openapi.yml
  format: yaml
  label: AskEditor Recipes API
  slug: askeditor-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-recipes-api-openapi.yml
- filename: askeditor-com-run-api-openapi.yml
  format: yaml
  label: AskEditor Run API
  slug: askeditor-com-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-run-api-openapi.yml
- filename: askeditor-com-uploads-api-openapi.yml
  format: yaml
  label: AskEditor Uploads API
  slug: askeditor-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askeditor-com/openapi/askeditor-com-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askeditor.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 20:43:28 2027 GMT
  host: askeditor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.askeditor.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AskEditor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AskEditor, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AskEditor
provider_slug: askeditor-com
slug: askeditor-com-domain-security
source_filename: askeditor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askeditor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 20:43:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.askeditor.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: askeditor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askeditor-com/security/askeditor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Editing
- Automation
- Productivity
---
