---
api_specs:
- filename: e2e-api-keys-api-openapi.yml
  format: yaml
  label: e2e Api Keys API
  slug: e2e-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-api-keys-api-openapi.yml
- filename: e2e-invitations-api-openapi.yml
  format: yaml
  label: e2e Invitations API
  slug: e2e-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-invitations-api-openapi.yml
- filename: e2e-me-api-openapi.yml
  format: yaml
  label: e2e Me API
  slug: e2e-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-me-api-openapi.yml
- filename: e2e-members-api-openapi.yml
  format: yaml
  label: e2e Members API
  slug: e2e-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-members-api-openapi.yml
- filename: e2e-organization-api-openapi.yml
  format: yaml
  label: e2e Organization API
  slug: e2e-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-api-openapi.yml
- filename: e2e-organization-slugs-api-openapi.yml
  format: yaml
  label: e2e Organization Slugs API
  slug: e2e-organization-slugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organization-slugs-api-openapi.yml
- filename: e2e-organizations-api-openapi.yml
  format: yaml
  label: e2e Organizations API
  slug: e2e-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-organizations-api-openapi.yml
- filename: e2e-personal-organization-api-openapi.yml
  format: yaml
  label: e2e Personal Organization API
  slug: e2e-personal-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-personal-organization-api-openapi.yml
- filename: e2e-projects-api-openapi.yml
  format: yaml
  label: e2e Projects API
  slug: e2e-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-projects-api-openapi.yml
- filename: e2e-provider-keys-api-openapi.yml
  format: yaml
  label: e2e Provider Keys API
  slug: e2e-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-provider-keys-api-openapi.yml
- filename: e2e-runs-api-openapi.yml
  format: yaml
  label: e2e Runs API
  slug: e2e-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-runs-api-openapi.yml
- filename: e2e-usage-api-openapi.yml
  format: yaml
  label: e2e Usage API
  slug: e2e-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-usage-api-openapi.yml
- filename: e2e-user-api-openapi.yml
  format: yaml
  label: e2e User API
  slug: e2e-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/e2e/openapi/e2e-user-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: e2e.com
  spf: true
hosts:
- cert_expires: Feb  1 13:13:04 2027 GMT
  host: e2e.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: e2e Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for e2e, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: e2e
provider_slug: e2e
slug: e2e-domain-security
source_filename: e2e-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: e2e.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:13:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: e2e.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/e2e/security/e2e-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software
- Verification
- Artificial Intelligence
- Testing
---
