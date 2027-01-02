---
api_specs:
- filename: descartes-3rd-party-tms-integration-api-openapi.yml
  format: yaml
  label: Descartes Systems Group 3rd Party TMS Integration API
  slug: descartes-3rd-party-tms-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-3rd-party-tms-integration-api-openapi.yml
- filename: descartes-api-xml-api-openapi.yml
  format: yaml
  label: Descartes Systems Group API - XML API
  slug: descartes-api-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-api-xml-api-openapi.yml
- filename: descartes-carrier-data-connection-and-communication-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Carrier Data Connection and Communication API
  slug: descartes-carrier-data-connection-and-communication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-carrier-data-connection-and-communication-api-openapi.yml
- filename: descartes-custom-integration-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Custom Integration API
  slug: descartes-custom-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-custom-integration-api-openapi.yml
- filename: descartes-export-api-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Export API
  slug: descartes-export-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-export-api-api-openapi.yml
- filename: descartes-fraudguard-carrier-and-load-lookup-api-openapi.yml
  format: yaml
  label: Descartes Systems Group FraudGuard Carrier and Load Lookup API
  slug: descartes-fraudguard-carrier-and-load-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-fraudguard-carrier-and-load-lookup-api-openapi.yml
- filename: descartes-import-api-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Import API
  slug: descartes-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-import-api-api-openapi.yml
- filename: descartes-load-visibility-order-creation-xml-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Load Visibility Order Creation - XML API
  slug: descartes-load-visibility-order-creation-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-load-visibility-order-creation-xml-api-openapi.yml
- filename: descartes-load-visibility-url-and-data-export-retrieval-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Load Visibility URL and Data Export Retrieval API
  slug: descartes-load-visibility-url-and-data-export-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-load-visibility-url-and-data-export-retrieval-api-openapi.yml
- filename: descartes-search-api-api-openapi.yml
  format: yaml
  label: Descartes Systems Group Search API
  slug: descartes-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descartes/openapi/descartes-search-api-api-openapi.yml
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
  domain: descartes.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - postman
  - webex
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: customsinfo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.descartes.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: www.customsinfo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: www.datamyne.com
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
name: Descartes Systems Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Descartes Systems Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Descartes Systems Group
provider_slug: descartes
slug: descartes-domain-security
source_filename: descartes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.descartes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: www.customsinfo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.datamyne.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: descartes.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - postman\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: customsinfo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/descartes/security/descartes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Supply Chain
- Freight Visibility
- Shipment Tracking
- Customs Compliance
- Global Trade
- Trade Content
- Carrier Sourcing
---
