---
api_specs:
- filename: searchcode-com-code-analyze-api-openapi.yml
  format: yaml
  label: Searchcode Code Analyze API
  slug: searchcode-com-code-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-analyze-api-openapi.yml
- filename: searchcode-com-code-file-tree-api-openapi.yml
  format: yaml
  label: Searchcode Code File Tree API
  slug: searchcode-com-code-file-tree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-file-tree-api-openapi.yml
- filename: searchcode-com-code-find-usages-api-openapi.yml
  format: yaml
  label: Searchcode Code Find Usages API
  slug: searchcode-com-code-find-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-find-usages-api-openapi.yml
- filename: searchcode-com-code-get-file-api-openapi.yml
  format: yaml
  label: Searchcode Code Get File API
  slug: searchcode-com-code-get-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-file-api-openapi.yml
- filename: searchcode-com-code-get-files-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Files API
  slug: searchcode-com-code-get-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-files-api-openapi.yml
- filename: searchcode-com-code-get-findings-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Findings API
  slug: searchcode-com-code-get-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-findings-api-openapi.yml
- filename: searchcode-com-code-search-api-openapi.yml
  format: yaml
  label: Searchcode Code Search API
  slug: searchcode-com-code-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-search-api-openapi.yml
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
  domain: searchcode.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 16:25:19 2027 GMT
  host: searchcode.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 19:05:53 2027 GMT
  host: api.searchcode.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Searchcode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Searchcode, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Searchcode
provider_slug: searchcode-com
slug: searchcode-com-domain-security
source_filename: searchcode-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searchcode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:25:19 2027 GMT\n  hsts: false\n- host: api.searchcode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:05:53 2027 GMT\n  hsts: null\ndomains:\n- domain: searchcode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchcode-com/security/searchcode-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Code Intelligence
- Search
- LLM
- Developer Tools
---
