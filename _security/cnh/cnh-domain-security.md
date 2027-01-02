---
api_specs:
- filename: cnh-equipment-api-openapi.yml
  format: yaml
  label: CNH Equipment API
  slug: cnh-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-equipment-api-openapi.yml
- filename: cnh-farm-setup-api-openapi.yml
  format: yaml
  label: CNH Farm Setup API
  slug: cnh-farm-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-farm-setup-api-openapi.yml
- filename: cnh-operations-api-openapi.yml
  format: yaml
  label: CNH Operations API
  slug: cnh-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-operations-api-openapi.yml
- filename: cnh-prescriptions-api-openapi.yml
  format: yaml
  label: CNH Prescriptions API
  slug: cnh-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-prescriptions-api-openapi.yml
- filename: cnh-tokens-api-openapi.yml
  format: yaml
  label: CNH Tokens API
  slug: cnh-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-tokens-api-openapi.yml
- filename: cnh-vehicle-telemetry-api-openapi.yml
  format: yaml
  label: CNH Vehicle Telemetry API
  slug: cnh-vehicle-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-vehicle-telemetry-api-openapi.yml
- filename: cnh-webhooks-api-openapi.yml
  format: yaml
  label: CNH Webhooks API
  slug: cnh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnh/openapi/cnh-webhooks-api-openapi.yml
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
  domain: cnhindustrial.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cnh.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - microsoft
  - miro
hosts:
- cert_expires: Jan 12 10:40:43 2027 GMT
  host: www.cnhindustrial.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: develop.cnh.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.fieldops.cnh.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CNH Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CNH, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CNH
provider_slug: cnh
slug: cnh-domain-security
source_filename: cnh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cnhindustrial.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 10:40:43 2027 GMT\n  hsts: false\n- host: develop.cnh.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: api.fieldops.cnh.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cnhindustrial.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cnh.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cnh/security/cnh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agriculture
- Construction
- Telematics
- Equipment
- Field Ops
---
