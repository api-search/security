---
api_specs:
- filename: lilt-create-api-openapi.yml
  format: yaml
  label: Lilt Create API
  slug: lilt-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-create-api-openapi.yml
- filename: lilt-documents-api-openapi.yml
  format: yaml
  label: Lilt Documents API
  slug: lilt-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-documents-api-openapi.yml
- filename: lilt-domains-api-openapi.yml
  format: yaml
  label: Lilt Domains API
  slug: lilt-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-domains-api-openapi.yml
- filename: lilt-files-api-openapi.yml
  format: yaml
  label: Lilt Files API
  slug: lilt-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-files-api-openapi.yml
- filename: lilt-jobs-api-openapi.yml
  format: yaml
  label: Lilt Jobs API
  slug: lilt-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-jobs-api-openapi.yml
- filename: lilt-languages-api-openapi.yml
  format: yaml
  label: Lilt Languages API
  slug: lilt-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-languages-api-openapi.yml
- filename: lilt-memories-api-openapi.yml
  format: yaml
  label: Lilt Memories API
  slug: lilt-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-memories-api-openapi.yml
- filename: lilt-projects-api-openapi.yml
  format: yaml
  label: Lilt Projects API
  slug: lilt-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-projects-api-openapi.yml
- filename: lilt-segments-api-openapi.yml
  format: yaml
  label: Lilt Segments API
  slug: lilt-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-segments-api-openapi.yml
- filename: lilt-translate-api-openapi.yml
  format: yaml
  label: Lilt Translate API
  slug: lilt-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-translate-api-openapi.yml
- filename: lilt-uploads-api-openapi.yml
  format: yaml
  label: Lilt Uploads API
  slug: lilt-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-uploads-api-openapi.yml
- filename: lilt-webhook-configuration-api-openapi.yml
  format: yaml
  label: Lilt Webhook Configuration API
  slug: lilt-webhook-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-webhook-configuration-api-openapi.yml
- filename: lilt-workflows-api-openapi.yml
  format: yaml
  label: Lilt Workflows API
  slug: lilt-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lilt/openapi/lilt-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lilt.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - notion
hosts:
- cert_expires: Jan 26 19:05:02 2027 GMT
  host: lilt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 01:29:36 2027 GMT
  host: support.lilt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 15:24:45 2027 GMT
  host: api.lilt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lilt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lilt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Lilt
provider_slug: lilt
slug: lilt-domain-security
source_filename: lilt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:05:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: support.lilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:29:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lilt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:24:45 2027 GMT\n  hsts: null\ndomains:\n- domain: lilt.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lilt/security/lilt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Translation
- Localization
- Machine Translation
- Language
- Content
- Translation Memory
- Agents
---
