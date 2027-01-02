---
api_specs:
- filename: apiman-actions-api-openapi.yml
  format: yaml
  label: Apiman Actions API
  slug: apiman-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-actions-api-openapi.yml
- filename: apiman-blobs-api-openapi.yml
  format: yaml
  label: Apiman Blobs API
  slug: apiman-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-blobs-api-openapi.yml
- filename: apiman-developers-api-openapi.yml
  format: yaml
  label: Apiman Developers API
  slug: apiman-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-developers-api-openapi.yml
- filename: apiman-devportal-api-openapi.yml
  format: yaml
  label: Apiman Devportal API
  slug: apiman-devportal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-devportal-api-openapi.yml
- filename: apiman-downloads-api-openapi.yml
  format: yaml
  label: Apiman Downloads API
  slug: apiman-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-downloads-api-openapi.yml
- filename: apiman-events-api-openapi.yml
  format: yaml
  label: Apiman Events API
  slug: apiman-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-events-api-openapi.yml
- filename: apiman-experimental-api-openapi.yml
  format: yaml
  label: Apiman Experimental API
  slug: apiman-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-experimental-api-openapi.yml
- filename: apiman-gateways-api-openapi.yml
  format: yaml
  label: Apiman Gateways API
  slug: apiman-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-gateways-api-openapi.yml
- filename: apiman-organizations-api-openapi.yml
  format: yaml
  label: Apiman Organizations API
  slug: apiman-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-organizations-api-openapi.yml
- filename: apiman-plugins-api-openapi.yml
  format: yaml
  label: Apiman Plugins API
  slug: apiman-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-plugins-api-openapi.yml
- filename: apiman-policy-definitions-api-openapi.yml
  format: yaml
  label: Apiman Policy Definitions API
  slug: apiman-policy-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-policy-definitions-api-openapi.yml
- filename: apiman-roles-api-openapi.yml
  format: yaml
  label: Apiman Roles API
  slug: apiman-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-roles-api-openapi.yml
- filename: apiman-search-api-openapi.yml
  format: yaml
  label: Apiman Search API
  slug: apiman-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-search-api-openapi.yml
- filename: apiman-system-api-openapi.yml
  format: yaml
  label: Apiman System API
  slug: apiman-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-system-api-openapi.yml
- filename: apiman-users-api-openapi.yml
  format: yaml
  label: Apiman Users API
  slug: apiman-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiman/openapi/apiman-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apiman.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 19 10:32:20 2027 GMT
  host: www.apiman.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apiman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apiman, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apiman
provider_slug: apiman
slug: apiman-domain-security
source_filename: apiman-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apiman.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 10:32:20 2027 GMT\n  hsts: false\ndomains:\n- domain: apiman.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiman/security/apiman-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Gateway
- API Management
- Developer Portal
- Java
- Open Source
---
