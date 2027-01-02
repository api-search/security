---
api_specs:
- filename: openaxia-com-applications-api-openapi.yml
  format: yaml
  label: OpenAxia Applications API
  slug: openaxia-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-applications-api-openapi.yml
- filename: openaxia-com-certifications-api-openapi.yml
  format: yaml
  label: OpenAxia Certifications API
  slug: openaxia-com-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-certifications-api-openapi.yml
- filename: openaxia-com-changes-api-openapi.yml
  format: yaml
  label: OpenAxia Changes API
  slug: openaxia-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-changes-api-openapi.yml
- filename: openaxia-com-companies-api-openapi.yml
  format: yaml
  label: OpenAxia Companies API
  slug: openaxia-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-companies-api-openapi.yml
- filename: openaxia-com-compare-api-openapi.yml
  format: yaml
  label: OpenAxia Compare API
  slug: openaxia-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-compare-api-openapi.yml
- filename: openaxia-com-events-api-openapi.yml
  format: yaml
  label: OpenAxia Events API
  slug: openaxia-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-events-api-openapi.yml
- filename: openaxia-com-products-api-openapi.yml
  format: yaml
  label: OpenAxia Products API
  slug: openaxia-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-products-api-openapi.yml
- filename: openaxia-com-replacements-api-openapi.yml
  format: yaml
  label: OpenAxia Replacements API
  slug: openaxia-com-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-replacements-api-openapi.yml
- filename: openaxia-com-series-api-openapi.yml
  format: yaml
  label: OpenAxia Series API
  slug: openaxia-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-series-api-openapi.yml
- filename: openaxia-com-signals-api-openapi.yml
  format: yaml
  label: OpenAxia Signals API
  slug: openaxia-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-signals-api-openapi.yml
- filename: openaxia-com-spec-templates-api-openapi.yml
  format: yaml
  label: OpenAxia Spec Templates API
  slug: openaxia-com-spec-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-spec-templates-api-openapi.yml
- filename: openaxia-com-openaxia-public-api-api-openapi.yml
  format: yaml
  label: OpenAxia OpenAxia Public API
  slug: openaxia-com-openaxia-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-openaxia-public-api-api-openapi.yml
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
  domain: openaxia.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 12:57:01 2027 GMT
  host: openaxia.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenAxia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenAxia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenAxia
provider_slug: openaxia-com
slug: openaxia-com-domain-security
source_filename: openaxia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openaxia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:57:01 2027 GMT\n  hsts: false\ndomains:\n- domain: openaxia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openaxia-com/security/openaxia-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Motors
- Automation
- Data API
- Smart Home
---
