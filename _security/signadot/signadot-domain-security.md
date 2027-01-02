---
api_specs:
- filename: signadot-cluster-api-openapi.yml
  format: yaml
  label: Signadot Cluster API
  slug: signadot-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signadot/openapi/signadot-cluster-api-openapi.yml
- filename: signadot-orgs-api-openapi.yml
  format: yaml
  label: Signadot Orgs API
  slug: signadot-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signadot/openapi/signadot-orgs-api-openapi.yml
- filename: signadot-resourceplugins-api-openapi.yml
  format: yaml
  label: Signadot ResourcePlugins API
  slug: signadot-resourceplugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signadot/openapi/signadot-resourceplugins-api-openapi.yml
- filename: signadot-routegroups-api-openapi.yml
  format: yaml
  label: Signadot RouteGroups API
  slug: signadot-routegroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signadot/openapi/signadot-routegroups-api-openapi.yml
- filename: signadot-sandboxes-api-openapi.yml
  format: yaml
  label: Signadot Sandboxes API
  slug: signadot-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signadot/openapi/signadot-sandboxes-api-openapi.yml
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
  domain: signadot.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  3 05:49:12 2027 GMT
  host: signadot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 05:49:12 2027 GMT
  host: www.signadot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.signadot.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Signadot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signadot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Signadot
provider_slug: signadot
slug: signadot-domain-security
source_filename: signadot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signadot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 05:49:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.signadot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 05:49:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.signadot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: signadot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signadot/security/signadot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Developer Tools
- Kubernetes
- Testing
- Ephemeral Environments
- Microservices
- Preview Environments
- Agentic Development
- Continuous Integration
- Developer Experience
---
