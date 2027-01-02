---
api_specs:
- filename: nevercode-app-previews-api-openapi.yml
  format: yaml
  label: Nevercode App Previews API
  slug: nevercode-app-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-app-previews-api-openapi.yml
- filename: nevercode-applications-api-openapi.yml
  format: yaml
  label: Nevercode Applications API
  slug: nevercode-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-applications-api-openapi.yml
- filename: nevercode-billing-api-openapi.yml
  format: yaml
  label: Nevercode Billing API
  slug: nevercode-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-billing-api-openapi.yml
- filename: nevercode-build-dashboards-api-openapi.yml
  format: yaml
  label: Nevercode Build Dashboards API
  slug: nevercode-build-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-build-dashboards-api-openapi.yml
- filename: nevercode-builds-api-openapi.yml
  format: yaml
  label: Nevercode Builds API
  slug: nevercode-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-builds-api-openapi.yml
- filename: nevercode-meta-api-openapi.yml
  format: yaml
  label: Nevercode Meta API
  slug: nevercode-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-meta-api-openapi.yml
- filename: nevercode-over-the-air-updates-api-openapi.yml
  format: yaml
  label: Nevercode Over-the-air Updates API
  slug: nevercode-over-the-air-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-over-the-air-updates-api-openapi.yml
- filename: nevercode-secrets-and-environment-vars-api-openapi.yml
  format: yaml
  label: Nevercode Secrets and Environment Vars API
  slug: nevercode-secrets-and-environment-vars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-secrets-and-environment-vars-api-openapi.yml
- filename: nevercode-team-invitations-api-openapi.yml
  format: yaml
  label: Nevercode Team Invitations API
  slug: nevercode-team-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-team-invitations-api-openapi.yml
- filename: nevercode-team-members-api-openapi.yml
  format: yaml
  label: Nevercode Team Members API
  slug: nevercode-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-team-members-api-openapi.yml
- filename: nevercode-teams-api-openapi.yml
  format: yaml
  label: Nevercode Teams API
  slug: nevercode-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-teams-api-openapi.yml
- filename: nevercode-tester-groups-api-openapi.yml
  format: yaml
  label: Nevercode Tester Groups API
  slug: nevercode-tester-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-tester-groups-api-openapi.yml
- filename: nevercode-users-api-openapi.yml
  format: yaml
  label: Nevercode Users API
  slug: nevercode-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nevercode/openapi/nevercode-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: codemagic.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: codemagic.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 27 01:38:02 2027 GMT
  host: docs.codemagic.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nevercode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nevercode, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Nevercode
provider_slug: nevercode
slug: nevercode-domain-security
source_filename: nevercode-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codemagic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.codemagic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 01:38:02 2027 GMT\n  hsts: false\ndomains:\n- domain: codemagic.io\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nevercode/security/nevercode-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Continuous Integration
- Continuous Delivery
- CI/CD
- DevOps
- Mobile
- Flutter
- Builds
- App Distribution
- Code Signing
- Developer Tools
---
