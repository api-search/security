---
api_specs:
- filename: dyno-nobel-robotslandingpage-api-openapi.yml
  format: yaml
  label: Dyno Nobel Robots Landing Page API
  slug: dyno-nobel-robotslandingpage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno-nobel/openapi/dyno-nobel-robotslandingpage-api-openapi.yml
- filename: dyno-nobel-robotstext-api-openapi.yml
  format: yaml
  label: Dyno Nobel Robots Text API
  slug: dyno-nobel-robotstext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno-nobel/openapi/dyno-nobel-robotstext-api-openapi.yml
- filename: dyno-nobel-searchapi-api-openapi.yml
  format: yaml
  label: Dyno Nobel Search API
  slug: dyno-nobel-searchapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno-nobel/openapi/dyno-nobel-searchapi-api-openapi.yml
- filename: dyno-nobel-sitemanifest-api-openapi.yml
  format: yaml
  label: Dyno Nobel Site Manifest API
  slug: dyno-nobel-sitemanifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyno-nobel/openapi/dyno-nobel-sitemanifest-api-openapi.yml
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
  domain: dynonobel.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - globalsign
  - google
hosts:
- cert_expires: Mar 10 05:34:41 2027 GMT
  host: www.dynonobel.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 09:36:31 2027 GMT
  host: dev.dynonobel.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dyno Nobel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dyno Nobel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dyno Nobel
provider_slug: dyno-nobel
slug: dyno-nobel-domain-security
source_filename: dyno-nobel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dynonobel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 05:34:41 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: dev.dynonobel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:36:31 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: dynonobel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dyno-nobel/security/dyno-nobel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Explosives
- Mining
- Industrial Manufacturing
- Blasting
- Australia
---
