---
api_specs:
- filename: oden-technologies-dashboards-api-openapi.yml
  format: yaml
  label: Oden Technologies Dashboards API
  slug: oden-technologies-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-dashboards-api-openapi.yml
- filename: oden-technologies-intervals-api-openapi.yml
  format: yaml
  label: Oden Technologies Intervals API
  slug: oden-technologies-intervals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-intervals-api-openapi.yml
- filename: oden-technologies-machine-groups-api-openapi.yml
  format: yaml
  label: Oden Technologies Machine Groups API
  slug: oden-technologies-machine-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-machine-groups-api-openapi.yml
- filename: oden-technologies-maintenance-work-orders-api-openapi.yml
  format: yaml
  label: Oden Technologies Maintenance Work Orders API
  slug: oden-technologies-maintenance-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-maintenance-work-orders-api-openapi.yml
- filename: oden-technologies-metric-groups-api-openapi.yml
  format: yaml
  label: Oden Technologies Metric Groups API
  slug: oden-technologies-metric-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-metric-groups-api-openapi.yml
- filename: oden-technologies-oql-api-openapi.yml
  format: yaml
  label: Oden Technologies OQL API
  slug: oden-technologies-oql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-oql-api-openapi.yml
- filename: oden-technologies-product-attributes-api-openapi.yml
  format: yaml
  label: Oden Technologies Product Attributes API
  slug: oden-technologies-product-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-product-attributes-api-openapi.yml
- filename: oden-technologies-product-mappings-api-openapi.yml
  format: yaml
  label: Oden Technologies Product Mappings API
  slug: oden-technologies-product-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-product-mappings-api-openapi.yml
- filename: oden-technologies-products-api-openapi.yml
  format: yaml
  label: Oden Technologies Products API
  slug: oden-technologies-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-products-api-openapi.yml
- filename: oden-technologies-quality-test-api-openapi.yml
  format: yaml
  label: Oden Technologies Quality Test API
  slug: oden-technologies-quality-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-quality-test-api-openapi.yml
- filename: oden-technologies-scrap-yield-data-api-openapi.yml
  format: yaml
  label: Oden Technologies Scrap/Yield Data API
  slug: oden-technologies-scrap-yield-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-scrap-yield-data-api-openapi.yml
- filename: oden-technologies-targets-api-openapi.yml
  format: yaml
  label: Oden Technologies Targets API
  slug: oden-technologies-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oden-technologies/openapi/oden-technologies-targets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issuewild "pki.goog"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "certificatemanager.goog"
  - 0 issue "certificatemanager.goog"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oden.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - twilio
- bimi: false
  caa:
  - 0 issue "certificatemanager.goog"
  - 0 issuewild "comodoca.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issuewild "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oden.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 06:37:47 2027 GMT
  host: oden.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 02:50:21 2027 GMT
  host: api.oden.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Oden Technologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oden Technologies, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Oden Technologies
provider_slug: oden-technologies
slug: oden-technologies-domain-security
source_filename: oden-technologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oden.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 06:37:47 2027 GMT\n  hsts: false\n- host: api.oden.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 02:50:21 2027 GMT\n  hsts: null\ndomains:\n- domain: oden.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"certificatemanager.goog\"\n  - 0 issue \"certificatemanager.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: oden.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certificatemanager.goog\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oden-technologies/security/oden-technologies-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Manufacturing
- Industrial IoT
- Analytics
- Artificial Intelligence
- Factory
- Manufacturing Analytics
---
