---
api_specs:
- filename: unmarkdown-com-convert-api-openapi.yml
  format: yaml
  label: Unmarkdown Convert API
  slug: unmarkdown-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-convert-api-openapi.yml
- filename: unmarkdown-com-demo-api-openapi.yml
  format: yaml
  label: Unmarkdown Demo API
  slug: unmarkdown-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-demo-api-openapi.yml
- filename: unmarkdown-com-documents-api-openapi.yml
  format: yaml
  label: Unmarkdown Documents API
  slug: unmarkdown-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-documents-api-openapi.yml
- filename: unmarkdown-com-templates-api-openapi.yml
  format: yaml
  label: Unmarkdown Templates API
  slug: unmarkdown-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-templates-api-openapi.yml
- filename: unmarkdown-com-usage-api-openapi.yml
  format: yaml
  label: Unmarkdown Usage API
  slug: unmarkdown-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unmarkdown-com/openapi/unmarkdown-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unmarkdown.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 18:28:11 2027 GMT
  host: unmarkdown.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 22:00:48 2027 GMT
  host: docs.unmarkdown.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 19:44:43 2027 GMT
  host: api.unmarkdown.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unmarkdown Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unmarkdown, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Unmarkdown
provider_slug: unmarkdown-com
slug: unmarkdown-com-domain-security
source_filename: unmarkdown-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unmarkdown.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 18:28:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.unmarkdown.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:00:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.unmarkdown.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 19:44:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unmarkdown.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unmarkdown-com/security/unmarkdown-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Markdown
- Publishing
- Templates
- Developers
- Document Formatting
- Destination
---
