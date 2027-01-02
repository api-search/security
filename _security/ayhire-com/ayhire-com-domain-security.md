---
api_specs:
- filename: ayhire-com-account-api-openapi.yml
  format: yaml
  label: ayhire-com Account API
  slug: ayhire-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-account-api-openapi.yml
- filename: ayhire-com-company-maps-api-openapi.yml
  format: yaml
  label: ayhire-com Company maps API
  slug: ayhire-com-company-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-company-maps-api-openapi.yml
- filename: ayhire-com-integrations-api-openapi.yml
  format: yaml
  label: ayhire-com Integrations API
  slug: ayhire-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-integrations-api-openapi.yml
- filename: ayhire-com-people-api-openapi.yml
  format: yaml
  label: ayhire-com People API
  slug: ayhire-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-people-api-openapi.yml
- filename: ayhire-com-research-api-openapi.yml
  format: yaml
  label: ayhire-com Research API
  slug: ayhire-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-research-api-openapi.yml
- filename: ayhire-com-roles-api-openapi.yml
  format: yaml
  label: ayhire-com Roles API
  slug: ayhire-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-roles-api-openapi.yml
- filename: ayhire-com-watching-api-openapi.yml
  format: yaml
  label: ayhire-com Watching API
  slug: ayhire-com-watching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-watching-api-openapi.yml
- filename: ayhire-com-workspaces-api-openapi.yml
  format: yaml
  label: ayhire-com Workspaces API
  slug: ayhire-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ayhire-com/openapi/ayhire-com-workspaces-api-openapi.yml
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
  domain: ayhire.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 09:33:11 2027 GMT
  host: ayhire.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ayhire-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ayhire-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ayhire-com
provider_slug: ayhire-com
slug: ayhire-com-domain-security
source_filename: ayhire-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ayhire.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:33:11 2027 GMT\n  hsts: false\ndomains:\n- domain: ayhire.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ayhire-com/security/ayhire-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hiring
- Developer Tools
- Recruiting
- Open Source
---
