---
api_specs:
- filename: boavizta-boaviztapi-demo-api-openapi.yml
  format: yaml
  label: Boavizta BOAVIZTAPI DEMO API
  slug: boavizta-boaviztapi-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-boaviztapi-demo-api-openapi.yml
- filename: boavizta-cloud-api-openapi.yml
  format: yaml
  label: Boavizta Cloud API
  slug: boavizta-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-cloud-api-openapi.yml
- filename: boavizta-component-api-openapi.yml
  format: yaml
  label: Boavizta Component API
  slug: boavizta-component-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-component-api-openapi.yml
- filename: boavizta-consumption-profile-api-openapi.yml
  format: yaml
  label: Boavizta Consumption Profile API
  slug: boavizta-consumption-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-consumption-profile-api-openapi.yml
- filename: boavizta-iot-api-openapi.yml
  format: yaml
  label: Boavizta Iot API
  slug: boavizta-iot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-iot-api-openapi.yml
- filename: boavizta-peripheral-api-openapi.yml
  format: yaml
  label: Boavizta Peripheral API
  slug: boavizta-peripheral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-peripheral-api-openapi.yml
- filename: boavizta-server-api-openapi.yml
  format: yaml
  label: Boavizta Server API
  slug: boavizta-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-server-api-openapi.yml
- filename: boavizta-terminal-api-openapi.yml
  format: yaml
  label: Boavizta Terminal API
  slug: boavizta-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-terminal-api-openapi.yml
- filename: boavizta-utils-api-openapi.yml
  format: yaml
  label: Boavizta Utils API
  slug: boavizta-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boavizta/openapi/boavizta-utils-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:sslabuse@cmakers.io"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boavizta.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 20:33:01 2027 GMT
  host: boavizta.org
  hsts: true
  hsts_max_age: 16000000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 17:56:19 2027 GMT
  host: doc.api.boavizta.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 18:21:39 2027 GMT
  host: api.boavizta.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Boavizta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boavizta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Boavizta
provider_slug: boavizta
slug: boavizta-domain-security
source_filename: boavizta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boavizta.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:33:01 2027 GMT\n  hsts: true\n  hsts_max_age: 16000000\n- host: doc.api.boavizta.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 17:56:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.boavizta.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:21:39 2027 GMT\n  hsts: null\ndomains:\n- domain: boavizta.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:sslabuse@cmakers.io\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boavizta/security/boavizta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sustainability
- Environmental Impact
- Carbon Footprint
- Green IT
- Cloud
- Open Source
- Non-Profit
---
