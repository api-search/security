---
api_specs:
- filename: hesiodholdings-com-compliance-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Compliance API
  slug: hesiodholdings-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-compliance-api-openapi.yml
- filename: hesiodholdings-com-coverage-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Coverage API
  slug: hesiodholdings-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-coverage-api-openapi.yml
- filename: hesiodholdings-com-datasets-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Datasets API
  slug: hesiodholdings-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-datasets-api-openapi.yml
- filename: hesiodholdings-com-documents-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Documents API
  slug: hesiodholdings-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-documents-api-openapi.yml
- filename: hesiodholdings-com-dot-bids-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Bids API
  slug: hesiodholdings-com-dot-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-bids-api-openapi.yml
- filename: hesiodholdings-com-dot-prices-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Prices API
  slug: hesiodholdings-com-dot-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-prices-api-openapi.yml
- filename: hesiodholdings-com-keys-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Keys API
  slug: hesiodholdings-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-keys-api-openapi.yml
- filename: hesiodholdings-com-lookup-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Lookup API
  slug: hesiodholdings-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-lookup-api-openapi.yml
- filename: hesiodholdings-com-nearby-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Nearby API
  slug: hesiodholdings-com-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-nearby-api-openapi.yml
- filename: hesiodholdings-com-search-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Search API
  slug: hesiodholdings-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-search-api-openapi.yml
- filename: hesiodholdings-com-series-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Series API
  slug: hesiodholdings-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-series-api-openapi.yml
- filename: hesiodholdings-com-summary-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Summary API
  slug: hesiodholdings-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-summary-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hesiodholdings.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 25 11:31:01 2027 GMT
  host: hesiodholdings.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hesiod Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hesiod Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hesiod Holdings
provider_slug: hesiodholdings-com
slug: hesiodholdings-com-domain-security
source_filename: hesiodholdings-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hesiodholdings.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 11:31:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hesiodholdings.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hesiodholdings-com/security/hesiodholdings-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI
- Construction
- Engineering
- Infrastructure
- Data
---
