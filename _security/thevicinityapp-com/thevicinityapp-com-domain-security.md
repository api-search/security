---
api_specs:
- filename: thevicinityapp-com-account-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Account API
  slug: thevicinityapp-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-account-api-openapi.yml
- filename: thevicinityapp-com-cities-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Cities API
  slug: thevicinityapp-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-cities-api-openapi.yml
- filename: thevicinityapp-com-discovery-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Discovery API
  slug: thevicinityapp-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-discovery-api-openapi.yml
- filename: thevicinityapp-com-events-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Events API
  slug: thevicinityapp-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-events-api-openapi.yml
- filename: thevicinityapp-com-intents-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Intents API
  slug: thevicinityapp-com-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-intents-api-openapi.yml
- filename: thevicinityapp-com-places-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Places API
  slug: thevicinityapp-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-places-api-openapi.yml
- filename: thevicinityapp-com-reference-api-openapi.yml
  format: yaml
  label: thevicinityapp-com Reference API
  slug: thevicinityapp-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thevicinityapp-com/openapi/thevicinityapp-com-reference-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thevicinityapp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 13:00:20 2027 GMT
  host: thevicinityapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 13:00:20 2027 GMT
  host: www.thevicinityapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: thevicinityapp-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thevicinityapp-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: thevicinityapp-com
provider_slug: thevicinityapp-com
slug: thevicinityapp-com-domain-security
source_filename: thevicinityapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thevicinityapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.thevicinityapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:00:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thevicinityapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thevicinityapp-com/security/thevicinityapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social
- Chat
- Location-based
- Community
- Mobile
---
