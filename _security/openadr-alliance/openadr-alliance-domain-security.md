---
api_specs:
- filename: openadr-alliance-auth-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Auth API
  slug: openadr-alliance-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-auth-api-openapi.yml
- filename: openadr-alliance-events-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Events API
  slug: openadr-alliance-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-events-api-openapi.yml
- filename: openadr-alliance-mqtt-notifier-api-openapi.yml
  format: yaml
  label: OpenADR Alliance MQTT Notifier API
  slug: openadr-alliance-mqtt-notifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-mqtt-notifier-api-openapi.yml
- filename: openadr-alliance-notifiers-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Notifiers API
  slug: openadr-alliance-notifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-notifiers-api-openapi.yml
- filename: openadr-alliance-programs-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Programs API
  slug: openadr-alliance-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-programs-api-openapi.yml
- filename: openadr-alliance-reports-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Reports API
  slug: openadr-alliance-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-reports-api-openapi.yml
- filename: openadr-alliance-resources-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Resources API
  slug: openadr-alliance-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-resources-api-openapi.yml
- filename: openadr-alliance-subscriptions-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Subscriptions API
  slug: openadr-alliance-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-subscriptions-api-openapi.yml
- filename: openadr-alliance-vens-api-openapi.yml
  format: yaml
  label: OpenADR Alliance Vens API
  slug: openadr-alliance-vens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openadr-alliance/openapi/openadr-alliance-vens-api-openapi.yml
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
  domain: openadr.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swaggerhub.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 22:39:02 2027 GMT
  host: www.openadr.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: virtserver.swaggerhub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenADR Alliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenADR Alliance, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenADR Alliance
provider_slug: openadr-alliance
slug: openadr-alliance-domain-security
source_filename: openadr-alliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openadr.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:39:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: virtserver.swaggerhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: openadr.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: swaggerhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openadr-alliance/security/openadr-alliance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United States
- Utilities
- Electricity
- Demand Response
- Grid
- DER
- OpenADR
- Standards
- Smart Grid
- EV Charging
- Certification
- Real-Time
---
