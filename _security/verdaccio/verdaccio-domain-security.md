---
api_specs:
- filename: verdaccio-dist-tags-api-openapi.yml
  format: yaml
  label: Verdaccio Dist Tags API
  slug: verdaccio-dist-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-dist-tags-api-openapi.yml
- filename: verdaccio-packages-api-openapi.yml
  format: yaml
  label: Verdaccio Packages API
  slug: verdaccio-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-packages-api-openapi.yml
- filename: verdaccio-profile-api-openapi.yml
  format: yaml
  label: Verdaccio Profile API
  slug: verdaccio-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-profile-api-openapi.yml
- filename: verdaccio-publish-api-openapi.yml
  format: yaml
  label: Verdaccio Publish API
  slug: verdaccio-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-publish-api-openapi.yml
- filename: verdaccio-search-api-openapi.yml
  format: yaml
  label: Verdaccio Search API
  slug: verdaccio-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-search-api-openapi.yml
- filename: verdaccio-tokens-api-openapi.yml
  format: yaml
  label: Verdaccio Tokens API
  slug: verdaccio-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-tokens-api-openapi.yml
- filename: verdaccio-user-api-openapi.yml
  format: yaml
  label: Verdaccio User API
  slug: verdaccio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-user-api-openapi.yml
- filename: verdaccio-utility-api-openapi.yml
  format: yaml
  label: Verdaccio Utility API
  slug: verdaccio-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verdaccio/openapi/verdaccio-utility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verdaccio.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 20:30:20 2027 GMT
  host: www.verdaccio.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Verdaccio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verdaccio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Verdaccio
provider_slug: verdaccio
slug: verdaccio-domain-security
source_filename: verdaccio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.verdaccio.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:30:20 2027 GMT\n  hsts: false\ndomains:\n- domain: verdaccio.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verdaccio/security/verdaccio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- npm
- Registry
- Package Manager
- Private Registry
- Proxy
- Node.js
- Open Source
- Self-Hosted
- YARN
- pnpm
- Docker
- Kubernetes
---
