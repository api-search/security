---
api_specs:
- filename: smarty-lookup-api-openapi.yml
  format: yaml
  label: Smarty Lookup API
  slug: smarty-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarty/openapi/smarty-lookup-api-openapi.yml
- filename: smarty-street-address-api-openapi.yml
  format: yaml
  label: Smarty Street Address API
  slug: smarty-street-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarty/openapi/smarty-street-address-api-openapi.yml
- filename: smarty-us-enrichment-api-openapi.yml
  format: yaml
  label: Smarty Us Enrichment API
  slug: smarty-us-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarty/openapi/smarty-us-enrichment-api-openapi.yml
- filename: smarty-us-extract-api-api-openapi.yml
  format: yaml
  label: Smarty US Extract API
  slug: smarty-us-extract-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarty/openapi/smarty-us-extract-api-api-openapi.yml
- filename: smarty-verify-api-openapi.yml
  format: yaml
  label: Smarty Verify API
  slug: smarty-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarty/openapi/smarty-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smarty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 15 22:18:04 2027 GMT
  host: www.smarty.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:09:36 2027 GMT
  host: us-street.api.smarty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:09:36 2027 GMT
  host: international-autocomplete.api.smarty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smarty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smarty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smarty
provider_slug: smarty
slug: smarty-domain-security
source_filename: smarty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smarty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 22:18:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us-street.api.smarty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:09:36 2027 GMT\n  hsts: null\n- host: international-autocomplete.api.smarty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:09:36 2027 GMT\n  hsts: null\ndomains:\n- domain: smarty.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarty/security/smarty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Address Verification
- Geocoding
- Address Autocomplete
- ZIP Code
- Address Intelligence
- Location Data
- International Address
- US Address
- Geospatial
---
