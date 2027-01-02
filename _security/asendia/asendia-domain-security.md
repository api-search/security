---
api_specs:
- filename: asendia-closeshipment-api-openapi.yml
  format: yaml
  label: Asendia Close Shipment API
  slug: asendia-closeshipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-closeshipment-api-openapi.yml
- filename: asendia-consolidation-api-openapi.yml
  format: yaml
  label: Asendia Consolidation API
  slug: asendia-consolidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-consolidation-api-openapi.yml
- filename: asendia-dpdtracking-api-openapi.yml
  format: yaml
  label: Asendia DPD Tracking API
  slug: asendia-dpdtracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-dpdtracking-api-openapi.yml
- filename: asendia-dws-api-openapi.yml
  format: yaml
  label: Asendia DWS API
  slug: asendia-dws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-dws-api-openapi.yml
- filename: asendia-externalinvoiceimport-api-openapi.yml
  format: yaml
  label: Asendia External Invoice Import API
  slug: asendia-externalinvoiceimport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-externalinvoiceimport-api-openapi.yml
- filename: asendia-fulfillment-api-openapi.yml
  format: yaml
  label: Asendia Fulfillment API
  slug: asendia-fulfillment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-fulfillment-api-openapi.yml
- filename: asendia-idmailinterface-api-openapi.yml
  format: yaml
  label: Asendia ID Mail Interface API
  slug: asendia-idmailinterface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-idmailinterface-api-openapi.yml
- filename: asendia-npi-api-openapi.yml
  format: yaml
  label: Asendia NPI API
  slug: asendia-npi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-npi-api-openapi.yml
- filename: asendia-parcel-api-openapi.yml
  format: yaml
  label: Asendia Parcel API
  slug: asendia-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-parcel-api-openapi.yml
- filename: asendia-pudolocator-api-openapi.yml
  format: yaml
  label: Asendia Pudo Locator API
  slug: asendia-pudolocator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-pudolocator-api-openapi.yml
- filename: asendia-puttolight-api-openapi.yml
  format: yaml
  label: Asendia Put To Light API
  slug: asendia-puttolight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-puttolight-api-openapi.yml
- filename: asendia-receptaclesorting-api-openapi.yml
  format: yaml
  label: Asendia Receptacle Sorting API
  slug: asendia-receptaclesorting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-receptaclesorting-api-openapi.yml
- filename: asendia-servicenow-api-openapi.yml
  format: yaml
  label: Asendia Service Now API
  slug: asendia-servicenow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-servicenow-api-openapi.yml
- filename: asendia-shippingplatform-api-openapi.yml
  format: yaml
  label: Asendia Shipping Platform API
  slug: asendia-shippingplatform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-shippingplatform-api-openapi.yml
- filename: asendia-shippingplatformbulk-api-openapi.yml
  format: yaml
  label: Asendia Shipping Platform Bulk API
  slug: asendia-shippingplatformbulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-shippingplatformbulk-api-openapi.yml
- filename: asendia-tracking-api-openapi.yml
  format: yaml
  label: Asendia Tracking API
  slug: asendia-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asendia/openapi/asendia-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@asendia.com"
  - 0 issue "rapidssl.com"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: asendia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: asendiausa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 21 16:38:53 2027 GMT
  host: www.asendia.com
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
- cert_expires: Feb 20 16:59:03 2027 GMT
  host: www.asendiausa.com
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
- cert_expires: Feb 13 17:08:00 2027 GMT
  host: a1api.asendiausa.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Asendia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Asendia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Asendia
provider_slug: asendia
slug: asendia-domain-security
source_filename: asendia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.asendia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:38:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.asendiausa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:59:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: a1api.asendiausa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:08:00 2027 GMT\n  hsts: null\ndomains:\n- domain: asendia.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@asendia.com\"\
  \n  - 0 issue \"rapidssl.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: asendiausa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/asendia/security/asendia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- Logistics
- Parcel
- Cross-border eCommerce
- Tracking
- Postal
---
