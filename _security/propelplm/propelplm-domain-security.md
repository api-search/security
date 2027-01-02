---
api_specs:
- filename: propelplm-assets-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) assets API
  slug: propelplm-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-assets-api-openapi.yml
- filename: propelplm-attachment-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Attachment API
  slug: propelplm-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-attachment-api-openapi.yml
- filename: propelplm-bill-of-material-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Bill of Material API
  slug: propelplm-bill-of-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-bill-of-material-api-openapi.yml
- filename: propelplm-bom-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) BOM API
  slug: propelplm-bom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-bom-api-openapi.yml
- filename: propelplm-categories-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) categories API
  slug: propelplm-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-categories-api-openapi.yml
- filename: propelplm-change-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Change API
  slug: propelplm-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-change-api-openapi.yml
- filename: propelplm-channels-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Channels API
  slug: propelplm-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-channels-api-openapi.yml
- filename: propelplm-configuration-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Configuration API
  slug: propelplm-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-configuration-api-openapi.yml
- filename: propelplm-item-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Item API
  slug: propelplm-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-item-api-openapi.yml
- filename: propelplm-manufactureritem-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) ManufacturerItem API
  slug: propelplm-manufactureritem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-manufactureritem-api-openapi.yml
- filename: propelplm-manufacturerpart-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) ManufacturerPart API
  slug: propelplm-manufacturerpart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-manufacturerpart-api-openapi.yml
- filename: propelplm-markup-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Markup API
  slug: propelplm-markup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-markup-api-openapi.yml
- filename: propelplm-products-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Products API
  slug: propelplm-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-products-api-openapi.yml
- filename: propelplm-variants-api-openapi.yml
  format: yaml
  label: Propel Software (Propel PLM) Variants API
  slug: propelplm-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propelplm/openapi/propelplm-variants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propelsoftware.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - postman
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propelplm.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 12 03:33:50 2027 GMT
  host: www.propelsoftware.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 17:34:03 2027 GMT
  host: developer.propelplm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: na85.salesforce.com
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
name: Propel Software (Propel PLM) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propel Software (Propel PLM), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Propel Software (Propel PLM)
provider_slug: propelplm
slug: propelplm-domain-security
source_filename: propelplm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propelsoftware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.propelplm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 17:34:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na85.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: propelsoftware.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - postman\n  - slack\n  mx: 3\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: propelplm.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propelplm/security/propelplm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- PLM
- Quality Management
- Product Information Management
- Manufacturing
- Salesforce
- Bill of Materials
- Change Management
---
