---
api_specs:
- filename: jb-hunt-transport-services-documents-api-openapi.yml
  format: yaml
  label: J.B. Hunt Transport Services Documents API
  slug: jb-hunt-transport-services-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jb-hunt-transport-services/openapi/jb-hunt-transport-services-documents-api-openapi.yml
- filename: jb-hunt-transport-services-orders-api-openapi.yml
  format: yaml
  label: J.B. Hunt Transport Services Orders API
  slug: jb-hunt-transport-services-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jb-hunt-transport-services/openapi/jb-hunt-transport-services-orders-api-openapi.yml
- filename: jb-hunt-transport-services-quotes-api-openapi.yml
  format: yaml
  label: J.B. Hunt Transport Services Quotes API
  slug: jb-hunt-transport-services-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jb-hunt-transport-services/openapi/jb-hunt-transport-services-quotes-api-openapi.yml
- filename: jb-hunt-transport-services-scheduling-api-openapi.yml
  format: yaml
  label: J.B. Hunt Transport Services Scheduling API
  slug: jb-hunt-transport-services-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jb-hunt-transport-services/openapi/jb-hunt-transport-services-scheduling-api-openapi.yml
- filename: jb-hunt-transport-services-tracking-api-openapi.yml
  format: yaml
  label: J.B. Hunt Transport Services Tracking API
  slug: jb-hunt-transport-services-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jb-hunt-transport-services/openapi/jb-hunt-transport-services-tracking-api-openapi.yml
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
  domain: jbhunt.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - miro
hosts:
- host: apiportal.jbhunt.com
  https: false
  https_record:
    present: false
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: www.jbhunt.com
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.jbhunt.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: J.B. Hunt Transport Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for J.B. Hunt Transport Services, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: J.B. Hunt Transport Services
provider_slug: jb-hunt-transport-services
slug: jb-hunt-transport-services-domain-security
source_filename: jb-hunt-transport-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiportal.jbhunt.com\n  https_record:\n    present: false\n  https: false\n- host: www.jbhunt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: api.jbhunt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: jbhunt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jb-hunt-transport-services/security/jb-hunt-transport-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freight
- Intermodal
- Logistics
- Shipping
- Supply Chain
- Transportation
- Trucking
- Fortune 500
---
