---
api_specs:
- filename: wiktionary-definition-api-openapi.yml
  format: yaml
  label: Wiktionary Definition API
  slug: wiktionary-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-definition-api-openapi.yml
- filename: wiktionary-expandtemplates-api-openapi.yml
  format: yaml
  label: Wiktionary ExpandTemplates API
  slug: wiktionary-expandtemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-expandtemplates-api-openapi.yml
- filename: wiktionary-file-api-openapi.yml
  format: yaml
  label: Wiktionary File API
  slug: wiktionary-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-file-api-openapi.yml
- filename: wiktionary-history-api-openapi.yml
  format: yaml
  label: Wiktionary History API
  slug: wiktionary-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-history-api-openapi.yml
- filename: wiktionary-page-api-openapi.yml
  format: yaml
  label: Wiktionary Page API
  slug: wiktionary-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-api-openapi.yml
- filename: wiktionary-parse-api-openapi.yml
  format: yaml
  label: Wiktionary Parse API
  slug: wiktionary-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-parse-api-openapi.yml
- filename: wiktionary-query-api-openapi.yml
  format: yaml
  label: Wiktionary Query API
  slug: wiktionary-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-query-api-openapi.yml
- filename: wiktionary-search-api-openapi.yml
  format: yaml
  label: Wiktionary Search API
  slug: wiktionary-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-search-api-openapi.yml
- filename: wiktionary-transform-api-openapi.yml
  format: yaml
  label: Wiktionary Transform API
  slug: wiktionary-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transform-api-openapi.yml
- filename: wiktionary-citation-api-openapi.yml
  format: yaml
  label: Wiktionary Citation API
  slug: wiktionary-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-citation-api-openapi.yml
- filename: wiktionary-math-api-openapi.yml
  format: yaml
  label: Wiktionary Math API
  slug: wiktionary-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-math-api-openapi.yml
- filename: wiktionary-mobile-api-openapi.yml
  format: yaml
  label: Wiktionary Mobile API
  slug: wiktionary-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-mobile-api-openapi.yml
- filename: wiktionary-offline-api-openapi.yml
  format: yaml
  label: Wiktionary Offline API
  slug: wiktionary-offline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-offline-api-openapi.yml
- filename: wiktionary-reading-lists-api-openapi.yml
  format: yaml
  label: Wiktionary Reading lists API
  slug: wiktionary-reading-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-reading-lists-api-openapi.yml
- filename: wiktionary-transforms-api-openapi.yml
  format: yaml
  label: Wiktionary Transforms API
  slug: wiktionary-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transforms-api-openapi.yml
- filename: wiktionary-open-search-api-openapi.yml
  format: yaml
  label: Wiktionary Open Search API
  slug: wiktionary-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-open-search-api-openapi.yml
- filename: wiktionary-page-content-api-openapi.yml
  format: yaml
  label: Wiktionary Page Content API
  slug: wiktionary-page-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-content-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:dns-admin@wikimedia.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wiktionary.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: en.wiktionary.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wiktionary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wiktionary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wiktionary
provider_slug: wiktionary
slug: wiktionary-domain-security
source_filename: wiktionary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.wiktionary.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\ndomains:\n- domain: wiktionary.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiktionary/security/wiktionary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dictionaries
- Open Source
- Wikimedia
- Media Wiki
- Linguistics
- Open Data
- Public APIs
---
