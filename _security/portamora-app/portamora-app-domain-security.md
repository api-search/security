---
api_specs:
- filename: portamora-app-admin-api-openapi.yml
  format: yaml
  label: Portamora Admin API
  slug: portamora-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-admin-api-openapi.yml
- filename: portamora-app-auth-api-openapi.yml
  format: yaml
  label: Portamora Auth API
  slug: portamora-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-auth-api-openapi.yml
- filename: portamora-app-comments-api-openapi.yml
  format: yaml
  label: Portamora Comments API
  slug: portamora-app-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-comments-api-openapi.yml
- filename: portamora-app-community-api-openapi.yml
  format: yaml
  label: Portamora Community API
  slug: portamora-app-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-community-api-openapi.yml
- filename: portamora-app-dashboard-api-openapi.yml
  format: yaml
  label: Portamora Dashboard API
  slug: portamora-app-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-dashboard-api-openapi.yml
- filename: portamora-app-images-api-openapi.yml
  format: yaml
  label: Portamora Images API
  slug: portamora-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-images-api-openapi.yml
- filename: portamora-app-me-api-openapi.yml
  format: yaml
  label: Portamora Me API
  slug: portamora-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-me-api-openapi.yml
- filename: portamora-app-mod-api-openapi.yml
  format: yaml
  label: Portamora Mod API
  slug: portamora-app-mod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-mod-api-openapi.yml
- filename: portamora-app-notices-api-openapi.yml
  format: yaml
  label: Portamora Notices API
  slug: portamora-app-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-notices-api-openapi.yml
- filename: portamora-app-reports-api-openapi.yml
  format: yaml
  label: Portamora Reports API
  slug: portamora-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-reports-api-openapi.yml
- filename: portamora-app-uploads-api-openapi.yml
  format: yaml
  label: Portamora Uploads API
  slug: portamora-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-uploads-api-openapi.yml
- filename: portamora-app-users-api-openapi.yml
  format: yaml
  label: Portamora Users API
  slug: portamora-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-users-api-openapi.yml
- filename: portamora-app-versions-api-openapi.yml
  format: yaml
  label: Portamora Versions API
  slug: portamora-app-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-versions-api-openapi.yml
- filename: portamora-app-worlds-api-openapi.yml
  format: yaml
  label: Portamora Worlds API
  slug: portamora-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portamora-app/openapi/portamora-app-worlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: portamora.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: portamora.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portamora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portamora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Portamora
provider_slug: portamora-app
slug: portamora-app-domain-security
source_filename: portamora-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: portamora.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: portamora.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portamora-app/security/portamora-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- 3D
- Artificial Intelligence
- Immersive
- Platform
- Visualization
---
