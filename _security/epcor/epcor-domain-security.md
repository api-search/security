---
api_specs:
- filename: epcor-boundaries-api-openapi.yml
  format: yaml
  label: EPCOR Boundaries API
  slug: epcor-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-boundaries-api-openapi.yml
- filename: epcor-catalog-api-openapi.yml
  format: yaml
  label: EPCOR Catalog API
  slug: epcor-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-catalog-api-openapi.yml
- filename: epcor-infrastructure-api-openapi.yml
  format: yaml
  label: EPCOR Infrastructure API
  slug: epcor-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-infrastructure-api-openapi.yml
- filename: epcor-power-outages-api-openapi.yml
  format: yaml
  label: EPCOR Power Outages API
  slug: epcor-power-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-power-outages-api-openapi.yml
- filename: epcor-service-areas-api-openapi.yml
  format: yaml
  label: EPCOR Service Areas API
  slug: epcor-service-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-service-areas-api-openapi.yml
- filename: epcor-us-water-outages-api-openapi.yml
  format: yaml
  label: EPCOR Us Water Outages API
  slug: epcor-us-water-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-us-water-outages-api-openapi.yml
- filename: epcor-water-outages-api-openapi.yml
  format: yaml
  label: EPCOR Water Outages API
  slug: epcor-water-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epcor/openapi/epcor-water-outages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: epcor.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - miro
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcgis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: www.epcor.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 21 23:59:59 2027 GMT
  host: customerportal.epcor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: services6.arcgis.com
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
name: EPCOR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EPCOR, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EPCOR
provider_slug: epcor
slug: epcor-domain-security
source_filename: epcor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.epcor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: customerportal.epcor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services6.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: epcor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arcgis.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/epcor/security/epcor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Canada
- Utilities
- Electricity
- Natural Gas
- Water
- Green Button
- Smart Metering
- Grid
- Ontario
- Alberta
- Outages
- Geospatial
- Open Data
---
