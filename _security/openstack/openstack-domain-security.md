---
api_specs:
- filename: openstack-domains-api-openapi.yml
  format: yaml
  label: OpenStack Domains API
  slug: openstack-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-domains-api-openapi.yml
- filename: openstack-endpoints-api-openapi.yml
  format: yaml
  label: OpenStack Endpoints API
  slug: openstack-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-endpoints-api-openapi.yml
- filename: openstack-flavors-api-openapi.yml
  format: yaml
  label: OpenStack Flavors API
  slug: openstack-flavors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-flavors-api-openapi.yml
- filename: openstack-groups-api-openapi.yml
  format: yaml
  label: OpenStack Groups API
  slug: openstack-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-groups-api-openapi.yml
- filename: openstack-images-api-openapi.yml
  format: yaml
  label: OpenStack Images API
  slug: openstack-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-images-api-openapi.yml
- filename: openstack-keypairs-api-openapi.yml
  format: yaml
  label: OpenStack Keypairs API
  slug: openstack-keypairs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-keypairs-api-openapi.yml
- filename: openstack-projects-api-openapi.yml
  format: yaml
  label: OpenStack Projects API
  slug: openstack-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-projects-api-openapi.yml
- filename: openstack-roles-api-openapi.yml
  format: yaml
  label: OpenStack Roles API
  slug: openstack-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-roles-api-openapi.yml
- filename: openstack-server-actions-api-openapi.yml
  format: yaml
  label: OpenStack Server Actions API
  slug: openstack-server-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-server-actions-api-openapi.yml
- filename: openstack-servers-api-openapi.yml
  format: yaml
  label: OpenStack Servers API
  slug: openstack-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-servers-api-openapi.yml
- filename: openstack-services-api-openapi.yml
  format: yaml
  label: OpenStack Services API
  slug: openstack-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-services-api-openapi.yml
- filename: openstack-tokens-api-openapi.yml
  format: yaml
  label: OpenStack Tokens API
  slug: openstack-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-tokens-api-openapi.yml
- filename: openstack-users-api-openapi.yml
  format: yaml
  label: OpenStack Users API
  slug: openstack-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-users-api-openapi.yml
- filename: openstack-versions-api-openapi.yml
  format: yaml
  label: OpenStack Versions API
  slug: openstack-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openstack/openapi/openstack-versions-api-openapi.yml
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
  domain: openstack.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 05:32:08 2027 GMT
  host: www.openstack.org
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
- cert_expires: Feb 12 02:12:44 2027 GMT
  host: docs.openstack.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenStack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenStack
provider_slug: openstack
slug: openstack-domain-security
source_filename: openstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openstack.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:32:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.openstack.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:12:44 2027 GMT\n  hsts: false\ndomains:\n- domain: openstack.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openstack/security/openstack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OpenStack
- Cloud Platform
- Infrastructure-as-a-Service
- Open Source
- Virtualization
- Linux Foundation
---
