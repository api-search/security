---
api_specs:
- filename: landmark-information-activities-api-openapi.yml
  format: yaml
  label: Landmark Information Group Activities API
  slug: landmark-information-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-activities-api-openapi.yml
- filename: landmark-information-cases-api-openapi.yml
  format: yaml
  label: Landmark Information Group Cases API
  slug: landmark-information-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-cases-api-openapi.yml
- filename: landmark-information-document-vaults-api-openapi.yml
  format: yaml
  label: Landmark Information Group Document Vaults API
  slug: landmark-information-document-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-document-vaults-api-openapi.yml
- filename: landmark-information-documents-api-openapi.yml
  format: yaml
  label: Landmark Information Group Documents API
  slug: landmark-information-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-documents-api-openapi.yml
- filename: landmark-information-milestones-api-openapi.yml
  format: yaml
  label: Landmark Information Group Milestones API
  slug: landmark-information-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-milestones-api-openapi.yml
- filename: landmark-information-order-experience-api-api-openapi.yml
  format: yaml
  label: Landmark Information Group Order Experience API
  slug: landmark-information-order-experience-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-order-experience-api-api-openapi.yml
- filename: landmark-information-quotes-api-openapi.yml
  format: yaml
  label: Landmark Information Group Quotes API
  slug: landmark-information-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-quotes-api-openapi.yml
- filename: landmark-information-transaction-requests-api-openapi.yml
  format: yaml
  label: Landmark Information Group Transaction Requests API
  slug: landmark-information-transaction-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landmark-information/openapi/landmark-information-transaction-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: landmark.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - miro
  - stripe
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issuewild "pki.goog"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: barbour-abi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb  9 15:15:39 2027 GMT
  host: www.landmark.co.uk
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: api.barbour-abi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.landmarkcloudservices.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Landmark Information Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Landmark Information Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Landmark Information Group
provider_slug: landmark-information
slug: landmark-information-domain-security
source_filename: landmark-information-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.landmark.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:15:39 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.barbour-abi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: null\n- host: www.landmarkcloudservices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: landmark.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: barbour-abi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/landmark-information/security/landmark-information-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- United Kingdom
- PropTech
- Property Data
- Conveyancing
- Land Registry
- Geospatial
- Valuation
- AML
- Planning Data
- Mortgage
---
