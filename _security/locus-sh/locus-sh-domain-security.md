---
api_specs:
- filename: locus-sh-homebasemaster-api-openapi.yml
  format: yaml
  label: Locus HomebaseMaster API
  slug: locus-sh-homebasemaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-homebasemaster-api-openapi.yml
- filename: locus-sh-order-api-openapi.yml
  format: yaml
  label: Locus Order API
  slug: locus-sh-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-order-api-openapi.yml
- filename: locus-sh-orderserviceability-api-openapi.yml
  format: yaml
  label: Locus OrderServiceability API
  slug: locus-sh-orderserviceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-orderserviceability-api-openapi.yml
- filename: locus-sh-personnelmaster-api-openapi.yml
  format: yaml
  label: Locus PersonnelMaster API
  slug: locus-sh-personnelmaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-personnelmaster-api-openapi.yml
- filename: locus-sh-rider-api-openapi.yml
  format: yaml
  label: Locus Rider API
  slug: locus-sh-rider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-rider-api-openapi.yml
- filename: locus-sh-riderpersona-api-openapi.yml
  format: yaml
  label: Locus RiderPersona API
  slug: locus-sh-riderpersona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-riderpersona-api-openapi.yml
- filename: locus-sh-roster-api-openapi.yml
  format: yaml
  label: Locus Roster API
  slug: locus-sh-roster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-roster-api-openapi.yml
- filename: locus-sh-servicetype-api-openapi.yml
  format: yaml
  label: Locus ServiceType API
  slug: locus-sh-servicetype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-servicetype-api-openapi.yml
- filename: locus-sh-servicetypeconfiguration-api-openapi.yml
  format: yaml
  label: Locus ServiceTypeConfiguration API
  slug: locus-sh-servicetypeconfiguration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-servicetypeconfiguration-api-openapi.yml
- filename: locus-sh-shifttag-api-openapi.yml
  format: yaml
  label: Locus ShiftTag API
  slug: locus-sh-shifttag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-shifttag-api-openapi.yml
- filename: locus-sh-teammaster-api-openapi.yml
  format: yaml
  label: Locus TeamMaster API
  slug: locus-sh-teammaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-teammaster-api-openapi.yml
- filename: locus-sh-transporter-api-openapi.yml
  format: yaml
  label: Locus Transporter API
  slug: locus-sh-transporter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-transporter-api-openapi.yml
- filename: locus-sh-vehicle-api-openapi.yml
  format: yaml
  label: Locus Vehicle API
  slug: locus-sh-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-vehicle-api-openapi.yml
- filename: locus-sh-vehiclemodel-api-openapi.yml
  format: yaml
  label: Locus VehicleModel API
  slug: locus-sh-vehiclemodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-vehiclemodel-api-openapi.yml
- filename: locus-sh-location-master-api-openapi.yml
  format: yaml
  label: Locus Location Master API
  slug: locus-sh-location-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-location-master-api-openapi.yml
- filename: locus-sh-sku-master-api-openapi.yml
  format: yaml
  label: Locus SKU Master API
  slug: locus-sh-sku-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-sku-master-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: locus.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: locus-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jul  3 06:09:17 2027 GMT
  host: locus.sh
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: docs.locus.sh
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 16 17:39:57 2027 GMT
  host: oms.locus-api.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Locus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Locus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Locus
provider_slug: locus-sh
slug: locus-sh-domain-security
source_filename: locus-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: locus.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 06:09:17 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.locus.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: false\n- host: oms.locus-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 17:39:57 2027 GMT\n  hsts: null\ndomains:\n- domain: locus.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: locus-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/locus-sh/security/locus-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Last Mile Delivery
- Route Optimization
- Dispatch Planning
- Transportation Management
- Fleet Management
- Supply Chain
- Order Management
- Fulfillment
- Track and Trace
- Retail
- E-Commerce
- Artificial Intelligence
- India
---
