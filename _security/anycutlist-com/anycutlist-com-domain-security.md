---
api_specs:
- filename: anycutlist-com-assembly-templates-api-openapi.yml
  format: yaml
  label: AnyCutlist Assembly Templates API
  slug: anycutlist-com-assembly-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-assembly-templates-api-openapi.yml
- filename: anycutlist-com-cutlists-api-openapi.yml
  format: yaml
  label: AnyCutlist Cutlists API
  slug: anycutlist-com-cutlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-cutlists-api-openapi.yml
- filename: anycutlist-com-exports-api-openapi.yml
  format: yaml
  label: AnyCutlist Exports API
  slug: anycutlist-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-exports-api-openapi.yml
- filename: anycutlist-com-files-api-openapi.yml
  format: yaml
  label: AnyCutlist Files API
  slug: anycutlist-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-files-api-openapi.yml
- filename: anycutlist-com-materials-api-openapi.yml
  format: yaml
  label: AnyCutlist Materials API
  slug: anycutlist-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-materials-api-openapi.yml
- filename: anycutlist-com-optimize-api-openapi.yml
  format: yaml
  label: AnyCutlist Optimize API
  slug: anycutlist-com-optimize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-optimize-api-openapi.yml
- filename: anycutlist-com-optimize-jobs-api-openapi.yml
  format: yaml
  label: AnyCutlist Optimize Jobs API
  slug: anycutlist-com-optimize-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-optimize-jobs-api-openapi.yml
- filename: anycutlist-com-parse-api-openapi.yml
  format: yaml
  label: AnyCutlist Parse API
  slug: anycutlist-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-parse-api-openapi.yml
- filename: anycutlist-com-parse-file-api-openapi.yml
  format: yaml
  label: AnyCutlist Parse File API
  slug: anycutlist-com-parse-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-parse-file-api-openapi.yml
- filename: anycutlist-com-parse-jobs-api-openapi.yml
  format: yaml
  label: AnyCutlist Parse Jobs API
  slug: anycutlist-com-parse-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-parse-jobs-api-openapi.yml
- filename: anycutlist-com-parse-text-api-openapi.yml
  format: yaml
  label: AnyCutlist Parse Text API
  slug: anycutlist-com-parse-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anycutlist-com/openapi/anycutlist-com-parse-text-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: anycutlist.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 00:55:19 2027 GMT
  host: anycutlist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 00:55:19 2027 GMT
  host: www.anycutlist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AnyCutlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AnyCutlist, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: AnyCutlist
provider_slug: anycutlist-com
slug: anycutlist-com-domain-security
source_filename: anycutlist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anycutlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.anycutlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 00:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: anycutlist.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anycutlist-com/security/anycutlist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Manufacturing
- Cutlist
- Kenya
- Software
---
