---
api_specs:
- filename: podio-applications-api-openapi.yml
  format: yaml
  label: Podio Applications API
  slug: podio-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podio/openapi/podio-applications-api-openapi.yml
- filename: podio-hooks-api-openapi.yml
  format: yaml
  label: Podio Hooks API
  slug: podio-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podio/openapi/podio-hooks-api-openapi.yml
- filename: podio-items-api-openapi.yml
  format: yaml
  label: Podio Items API
  slug: podio-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podio/openapi/podio-items-api-openapi.yml
- filename: podio-tasks-api-openapi.yml
  format: yaml
  label: Podio Tasks API
  slug: podio-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podio/openapi/podio-tasks-api-openapi.yml
- filename: podio-oauth-api-openapi.yml
  format: yaml
  label: Podio O Auth API
  slug: podio-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podio/openapi/podio-oauth-api-openapi.yml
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
  domain: podio.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: www.podio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: developers.podio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: api.podio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Podio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Podio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Podio
provider_slug: podio
slug: podio-domain-security
source_filename: podio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.podio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\n- host: developers.podio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.podio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: podio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/podio/security/podio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Work Management
- Collaboration
- Project Management
- CRM
- Workflows
- Custom Apps
---
