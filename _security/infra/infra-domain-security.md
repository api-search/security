---
api_specs:
- filename: infra-authentication-api-openapi.yml
  format: yaml
  label: Infra Authentication API
  slug: infra-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-authentication-api-openapi.yml
- filename: infra-destinations-api-openapi.yml
  format: yaml
  label: Infra Destinations API
  slug: infra-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-destinations-api-openapi.yml
- filename: infra-grants-api-openapi.yml
  format: yaml
  label: Infra Grants API
  slug: infra-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-grants-api-openapi.yml
- filename: infra-groups-api-openapi.yml
  format: yaml
  label: Infra Groups API
  slug: infra-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-groups-api-openapi.yml
- filename: infra-organizations-api-openapi.yml
  format: yaml
  label: Infra Organizations API
  slug: infra-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-organizations-api-openapi.yml
- filename: infra-providers-api-openapi.yml
  format: yaml
  label: Infra Providers API
  slug: infra-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-providers-api-openapi.yml
- filename: infra-settings-api-openapi.yml
  format: yaml
  label: Infra Settings API
  slug: infra-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-settings-api-openapi.yml
- filename: infra-users-api-openapi.yml
  format: yaml
  label: Infra Users API
  slug: infra-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infra/openapi/infra-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: infrahq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb  4 22:42:46 2027 GMT
  host: infrahq.com
  hsts: true
  hsts_max_age: 31536000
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
- host: api.infrahq.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infra, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Infra
provider_slug: infra
slug: infra-domain-security
source_filename: infra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infrahq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 22:42:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.infrahq.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: infrahq.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infra/security/infra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Identity
- Identity and Access Management
- Authentication
- Authorization
- Infrastructure
- Kubernetes
- OpenID Connect
- Security
- Open Source
---
