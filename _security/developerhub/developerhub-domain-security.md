---
api_specs:
- filename: developerhub-documentation-api-openapi.yml
  format: yaml
  label: DeveloperHub Documentation API
  slug: developerhub-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-documentation-api-openapi.yml
- filename: developerhub-project-api-openapi.yml
  format: yaml
  label: DeveloperHub Project API
  slug: developerhub-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-project-api-openapi.yml
- filename: developerhub-reader-access-api-openapi.yml
  format: yaml
  label: DeveloperHub Reader Access API
  slug: developerhub-reader-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-reader-access-api-openapi.yml
- filename: developerhub-changelog-api-openapi.yml
  format: yaml
  label: DeveloperHub Changelog API
  slug: developerhub-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-changelog-api-openapi.yml
- filename: developerhub-page-api-openapi.yml
  format: yaml
  label: DeveloperHub Page API
  slug: developerhub-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-page-api-openapi.yml
- filename: developerhub-reference-api-openapi.yml
  format: yaml
  label: DeveloperHub Reference API
  slug: developerhub-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-reference-api-openapi.yml
- filename: developerhub-version-api-openapi.yml
  format: yaml
  label: DeveloperHub Version API
  slug: developerhub-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-version-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: developerhub.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 21 11:44:20 2027 GMT
  host: developerhub.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 19:52:43 2027 GMT
  host: api.developerhub.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 19:52:43 2027 GMT
  host: docs.developerhub.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DeveloperHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DeveloperHub, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DeveloperHub
provider_slug: developerhub
slug: developerhub-domain-security
source_filename: developerhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developerhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 11:44:20 2027 GMT\n  hsts: false\n- host: api.developerhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:52:43 2027 GMT\n  hsts: false\n- host: docs.developerhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:52:43 2027 GMT\n  hsts: false\ndomains:\n- domain: developerhub.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/developerhub/security/developerhub-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Reference
- Developer Portal
- Documentation
- Knowledge Base
- OpenAPI
- Docs as Code
- MCP
- Agent Skills
---
