---
api_specs:
- filename: openinfra-foundation-auth-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Auth API
  slug: openinfra-foundation-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-auth-api-openapi.yml
- filename: openinfra-foundation-credentials-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Credentials API
  slug: openinfra-foundation-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-credentials-api-openapi.yml
- filename: openinfra-foundation-domains-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Domains API
  slug: openinfra-foundation-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-domains-api-openapi.yml
- filename: openinfra-foundation-endpoints-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Endpoints API
  slug: openinfra-foundation-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-endpoints-api-openapi.yml
- filename: openinfra-foundation-extensions-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Extensions API
  slug: openinfra-foundation-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-extensions-api-openapi.yml
- filename: openinfra-foundation-groups-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Groups API
  slug: openinfra-foundation-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-groups-api-openapi.yml
- filename: openinfra-foundation-networks-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Networks API
  slug: openinfra-foundation-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-networks-api-openapi.yml
- filename: openinfra-foundation-roles-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Roles API
  slug: openinfra-foundation-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-roles-api-openapi.yml
- filename: openinfra-foundation-servers-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Servers API
  slug: openinfra-foundation-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-servers-api-openapi.yml
- filename: openinfra-foundation-users-api-openapi.yml
  format: yaml
  label: OpenInfra Foundation Users API
  slug: openinfra-foundation-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openinfra-foundation/openapi/openinfra-foundation-users-api-openapi.yml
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
  domain: openinfra.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: katacontainers.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 17:07:21 2027 GMT
  host: openinfra.org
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
- cert_expires: Mar  8 22:10:41 2027 GMT
  host: katacontainers.io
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
- cert_expires: Mar  8 16:57:18 2027 GMT
  host: www.starlingx.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenInfra Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenInfra Foundation, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenInfra Foundation
provider_slug: openinfra-foundation
slug: openinfra-foundation-domain-security
source_filename: openinfra-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openinfra.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:07:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: katacontainers.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:10:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.starlingx.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:57:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openinfra.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\
  \ []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: katacontainers.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openinfra-foundation/security/openinfra-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Computing
- Infrastructure
- Linux Foundation
- OpenStack
- Kata Containers
- StarlingX
- Zuul
---
