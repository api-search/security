---
api_specs:
- filename: birthchartapi-com-composite-api-openapi.yml
  format: yaml
  label: Birth Chart API Composite API
  slug: birthchartapi-com-composite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-composite-api-openapi.yml
- filename: birthchartapi-com-natal-core-api-openapi.yml
  format: yaml
  label: Birth Chart API Natal core API
  slug: birthchartapi-com-natal-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-natal-core-api-openapi.yml
- filename: birthchartapi-com-natal-more-api-openapi.yml
  format: yaml
  label: Birth Chart API Natal, more API
  slug: birthchartapi-com-natal-more-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-natal-more-api-openapi.yml
- filename: birthchartapi-com-persona-api-openapi.yml
  format: yaml
  label: Birth Chart API Persona API
  slug: birthchartapi-com-persona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-persona-api-openapi.yml
- filename: birthchartapi-com-places-api-openapi.yml
  format: yaml
  label: Birth Chart API Places API
  slug: birthchartapi-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-places-api-openapi.yml
- filename: birthchartapi-com-progressions-api-openapi.yml
  format: yaml
  label: Birth Chart API Progressions API
  slug: birthchartapi-com-progressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-progressions-api-openapi.yml
- filename: birthchartapi-com-returns-and-prenatal-api-openapi.yml
  format: yaml
  label: Birth Chart API Returns and prenatal API
  slug: birthchartapi-com-returns-and-prenatal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-returns-and-prenatal-api-openapi.yml
- filename: birthchartapi-com-synastry-and-compatibility-api-openapi.yml
  format: yaml
  label: Birth Chart API Synastry and compatibility API
  slug: birthchartapi-com-synastry-and-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-synastry-and-compatibility-api-openapi.yml
- filename: birthchartapi-com-transits-api-openapi.yml
  format: yaml
  label: Birth Chart API Transits API
  slug: birthchartapi-com-transits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birthchartapi-com/openapi/birthchartapi-com-transits-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: birthchartapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 16:04:16 2027 GMT
  host: birthchartapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Birth Chart API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Birth Chart API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Birth Chart API
provider_slug: birthchartapi-com
slug: birthchartapi-com-domain-security
source_filename: birthchartapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: birthchartapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 16:04:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: birthchartapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/birthchartapi-com/security/birthchartapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Astrology
- Data
- JSON
- Western
---
