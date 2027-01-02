---
api_specs:
- filename: robopartpicker-com-boms-api-openapi.yml
  format: yaml
  label: RoboPartPicker Boms API
  slug: robopartpicker-com-boms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robopartpicker-com/openapi/robopartpicker-com-boms-api-openapi.yml
- filename: robopartpicker-com-components-api-openapi.yml
  format: yaml
  label: RoboPartPicker Components API
  slug: robopartpicker-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robopartpicker-com/openapi/robopartpicker-com-components-api-openapi.yml
- filename: robopartpicker-com-health-api-openapi.yml
  format: yaml
  label: RoboPartPicker Health API
  slug: robopartpicker-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robopartpicker-com/openapi/robopartpicker-com-health-api-openapi.yml
- filename: robopartpicker-com-marketplace-api-openapi.yml
  format: yaml
  label: RoboPartPicker Marketplace API
  slug: robopartpicker-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robopartpicker-com/openapi/robopartpicker-com-marketplace-api-openapi.yml
- filename: robopartpicker-com-projects-api-openapi.yml
  format: yaml
  label: RoboPartPicker Projects API
  slug: robopartpicker-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robopartpicker-com/openapi/robopartpicker-com-projects-api-openapi.yml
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
  domain: robopartpicker.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 08:16:25 2027 GMT
  host: robopartpicker.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoboPartPicker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoboPartPicker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RoboPartPicker
provider_slug: robopartpicker-com
slug: robopartpicker-com-domain-security
source_filename: robopartpicker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robopartpicker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 08:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: robopartpicker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robopartpicker-com/security/robopartpicker-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Robotics
- Bills of Materials
- Component Catalog
- Sourcing Guides
- Open Source
---
