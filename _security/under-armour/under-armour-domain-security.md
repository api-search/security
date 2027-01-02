---
api_specs:
- filename: under-armour-devices-api-openapi.yml
  format: yaml
  label: Under Armour Devices API
  slug: under-armour-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-devices-api-openapi.yml
- filename: under-armour-heart-rate-zones-api-openapi.yml
  format: yaml
  label: Under Armour Heart Rate Zones API
  slug: under-armour-heart-rate-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-heart-rate-zones-api-openapi.yml
- filename: under-armour-routes-api-openapi.yml
  format: yaml
  label: Under Armour Routes API
  slug: under-armour-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-routes-api-openapi.yml
- filename: under-armour-users-api-openapi.yml
  format: yaml
  label: Under Armour Users API
  slug: under-armour-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-users-api-openapi.yml
- filename: under-armour-webhooks-api-openapi.yml
  format: yaml
  label: Under Armour Webhooks API
  slug: under-armour-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-webhooks-api-openapi.yml
- filename: under-armour-workouts-api-openapi.yml
  format: yaml
  label: Under Armour Workouts API
  slug: under-armour-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/under-armour/openapi/under-armour-workouts-api-openapi.yml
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
  domain: under-armour.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mapmyfitness.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- host: www.under-armour.com
  https: false
  https_record:
    present: false
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: developer.mapmyfitness.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.ua.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Under Armour Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Under Armour, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Under Armour
provider_slug: under-armour
slug: under-armour-domain-security
source_filename: under-armour-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.under-armour.com\n  https_record:\n    present: false\n  https: false\n- host: developer.mapmyfitness.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: false\n- host: api.ua.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: under-armour.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mapmyfitness.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/under-armour/security/under-armour-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fitness
- Health
- Wearables
- Connected Fitness
- Sports
- Fortune 1000
---
