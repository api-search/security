---
api_specs:
- filename: rendley-com-ai-api-openapi.yml
  format: yaml
  label: Rendley AI API
  slug: rendley-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-ai-api-openapi.yml
- filename: rendley-com-brand-kit-api-openapi.yml
  format: yaml
  label: Rendley Brand Kit API
  slug: rendley-com-brand-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-brand-kit-api-openapi.yml
- filename: rendley-com-exports-api-openapi.yml
  format: yaml
  label: Rendley Exports API
  slug: rendley-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-exports-api-openapi.yml
- filename: rendley-com-jobs-api-openapi.yml
  format: yaml
  label: Rendley Jobs API
  slug: rendley-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-jobs-api-openapi.yml
- filename: rendley-com-library-api-openapi.yml
  format: yaml
  label: Rendley Library API
  slug: rendley-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-library-api-openapi.yml
- filename: rendley-com-projects-api-openapi.yml
  format: yaml
  label: Rendley Projects API
  slug: rendley-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-projects-api-openapi.yml
- filename: rendley-com-social-api-openapi.yml
  format: yaml
  label: Rendley Social API
  slug: rendley-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-social-api-openapi.yml
- filename: rendley-com-templates-api-openapi.yml
  format: yaml
  label: Rendley Templates API
  slug: rendley-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-templates-api-openapi.yml
- filename: rendley-com-uploads-api-openapi.yml
  format: yaml
  label: Rendley Uploads API
  slug: rendley-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-uploads-api-openapi.yml
- filename: rendley-com-users-api-openapi.yml
  format: yaml
  label: Rendley Users API
  slug: rendley-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-users-api-openapi.yml
- filename: rendley-com-workspaces-api-openapi.yml
  format: yaml
  label: Rendley Workspaces API
  slug: rendley-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rendley-com/openapi/rendley-com-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rendley.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan 27 10:43:12 2027 GMT
  host: rendley.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 10:43:04 2027 GMT
  host: docs.rendley.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 10:42:58 2027 GMT
  host: api.rendley.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rendley Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rendley, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rendley
provider_slug: rendley-com
slug: rendley-com-domain-security
source_filename: rendley-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rendley.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:43:12 2027 GMT\n  hsts: false\n- host: docs.rendley.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 10:43:04 2027 GMT\n  hsts: false\n- host: api.rendley.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:42:58 2027 GMT\n  hsts: null\ndomains:\n- domain: rendley.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rendley-com/security/rendley-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Video Automation
- Artificial Intelligence
- Platform
---
