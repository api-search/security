---
api_specs:
- filename: aeso-aiesgencapacity-api-openapi.yml
  format: yaml
  label: AESO AIES Gen Capacity API
  slug: aeso-aiesgencapacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-aiesgencapacity-api-openapi.yml
- filename: aeso-csd-api-openapi.yml
  format: yaml
  label: AESO Csd API
  slug: aeso-csd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-csd-api-openapi.yml
- filename: aeso-interchange-api-openapi.yml
  format: yaml
  label: AESO Interchange API
  slug: aeso-interchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-interchange-api-openapi.yml
- filename: aeso-load-api-openapi.yml
  format: yaml
  label: AESO Load API
  slug: aeso-load-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-load-api-openapi.yml
- filename: aeso-loadoutagereport-api-openapi.yml
  format: yaml
  label: AESO Load Outage Report API
  slug: aeso-loadoutagereport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-loadoutagereport-api-openapi.yml
- filename: aeso-meritorder-api-openapi.yml
  format: yaml
  label: AESO Merit Order API
  slug: aeso-meritorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-meritorder-api-openapi.yml
- filename: aeso-meteredvolume-api-openapi.yml
  format: yaml
  label: AESO Meteredvolume API
  slug: aeso-meteredvolume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-meteredvolume-api-openapi.yml
- filename: aeso-operatingreserveoffercontrol-api-openapi.yml
  format: yaml
  label: AESO Operating Reserve Offer Control API
  slug: aeso-operatingreserveoffercontrol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-operatingreserveoffercontrol-api-openapi.yml
- filename: aeso-outage-api-openapi.yml
  format: yaml
  label: AESO Outage API
  slug: aeso-outage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-outage-api-openapi.yml
- filename: aeso-poolparticipantlist-api-openapi.yml
  format: yaml
  label: AESO Poolparticipantlist API
  slug: aeso-poolparticipantlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-poolparticipantlist-api-openapi.yml
- filename: aeso-unitcommitment-api-openapi.yml
  format: yaml
  label: AESO Unit Commitment API
  slug: aeso-unitcommitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-unitcommitment-api-openapi.yml
- filename: aeso-asset-list-api-openapi.yml
  format: yaml
  label: AESO Asset List API
  slug: aeso-asset-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-asset-list-api-openapi.yml
- filename: aeso-price-api-openapi.yml
  format: yaml
  label: AESO Price API
  slug: aeso-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aeso/openapi/aeso-price-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issuewild "digicert.com"
  - 0 issue "starfieldtech.com"
  - 0 issue "ssl.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aeso.ca
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - microsoft
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.aeso.ca
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: ets.aeso.ca
  https: false
  https_record:
    present: false
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: developer-apim.aeso.ca
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AESO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AESO, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AESO
provider_slug: aeso
slug: aeso-domain-security
source_filename: aeso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aeso.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\n- host: ets.aeso.ca\n  https_record:\n    present: false\n  https: false\n- host: developer-apim.aeso.ca\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aeso.ca\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aeso/security/aeso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Canada
- Alberta
- Electricity
- Energy Markets
- Grid
- System Operator
- Market Operator
- Open Energy Data
- Wholesale Power
- Demand Response
- Renewables
- Utilities
---
