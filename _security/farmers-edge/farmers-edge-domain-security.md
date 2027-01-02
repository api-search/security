---
api_specs:
- filename: farmers-edge-canplug-api-openapi.yml
  format: yaml
  label: Farmers Edge Canplug API
  slug: farmers-edge-canplug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-canplug-api-openapi.yml
- filename: farmers-edge-carbon-api-openapi.yml
  format: yaml
  label: Farmers Edge Carbon API
  slug: farmers-edge-carbon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-carbon-api-openapi.yml
- filename: farmers-edge-client-api-openapi.yml
  format: yaml
  label: Farmers Edge Client API
  slug: farmers-edge-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-client-api-openapi.yml
- filename: farmers-edge-contact-api-openapi.yml
  format: yaml
  label: Farmers Edge Contact API
  slug: farmers-edge-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-contact-api-openapi.yml
- filename: farmers-edge-gridcalc-api-openapi.yml
  format: yaml
  label: Farmers Edge Gridcalc API
  slug: farmers-edge-gridcalc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-gridcalc-api-openapi.yml
- filename: farmers-edge-hefty-api-openapi.yml
  format: yaml
  label: Farmers Edge Hefty API
  slug: farmers-edge-hefty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-hefty-api-openapi.yml
- filename: farmers-edge-integrations-api-openapi.yml
  format: yaml
  label: Farmers Edge Integrations API
  slug: farmers-edge-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-integrations-api-openapi.yml
- filename: farmers-edge-labcommand-api-openapi.yml
  format: yaml
  label: Farmers Edge Labcommand API
  slug: farmers-edge-labcommand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-labcommand-api-openapi.yml
- filename: farmers-edge-payments-api-openapi.yml
  format: yaml
  label: Farmers Edge Payments API
  slug: farmers-edge-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-payments-api-openapi.yml
- filename: farmers-edge-recengine-api-openapi.yml
  format: yaml
  label: Farmers Edge Recengine API
  slug: farmers-edge-recengine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-recengine-api-openapi.yml
- filename: farmers-edge-token-login-api-openapi.yml
  format: yaml
  label: Farmers Edge Token Login API
  slug: farmers-edge-token-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmers-edge/openapi/farmers-edge-token-login-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: farmcommand.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: www.farmcommand.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: developer.farmcommand.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 23:59:59 2027 GMT
  host: admin.farmcommand.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Farmers Edge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farmers Edge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Farmers Edge
provider_slug: farmers-edge
slug: farmers-edge-domain-security
source_filename: farmers-edge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.farmcommand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.farmcommand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: null\n- host: admin.farmcommand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: farmcommand.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farmers-edge/security/farmers-edge-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Enterprise
- Agriculture
- Precision Agriculture
- AgTech
- Farm Management
- Digital Agriculture
- IoT
- Weather
- Carbon
---
