---
api_specs:
- filename: npm-registry-api-openapi.yml
  format: yaml
  label: npm Registry API
  slug: registry
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-registry-api-openapi.yml
- filename: npm-hooks-api-openapi.yml
  format: yaml
  label: npm Hooks API
  slug: hooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-hooks-api-openapi.yml
- filename: npm-downloads-api-openapi.yml
  format: yaml
  label: npm Downloads API
  slug: npm-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-downloads-api-openapi.yml
- filename: npm-packages-api-openapi.yml
  format: yaml
  label: npm Packages API
  slug: npm-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-packages-api-openapi.yml
- filename: npm-search-api-openapi.yml
  format: yaml
  label: npm Search API
  slug: npm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-search-api-openapi.yml
- filename: npm-trusted-publishers-api-openapi.yml
  format: yaml
  label: npm Trusted Publishers API
  slug: npm-trusted-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-trusted-publishers-api-openapi.yml
- filename: npm-access-api-openapi.yml
  format: yaml
  label: npm Access API
  slug: npm-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-access-api-openapi.yml
- filename: npm-audit-api-openapi.yml
  format: yaml
  label: npm Audit API
  slug: npm-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-audit-api-openapi.yml
- filename: npm-org-api-openapi.yml
  format: yaml
  label: npm Org API
  slug: npm-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-org-api-openapi.yml
- filename: npm-publish-api-openapi.yml
  format: yaml
  label: npm Publish API
  slug: npm-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-publish-api-openapi.yml
- filename: npm-stage-api-openapi.yml
  format: yaml
  label: npm Stage API
  slug: npm-stage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-stage-api-openapi.yml
- filename: npm-team-api-openapi.yml
  format: yaml
  label: npm Team API
  slug: npm-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-team-api-openapi.yml
- filename: npm-trust-api-openapi.yml
  format: yaml
  label: npm Trust API
  slug: npm-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-trust-api-openapi.yml
- filename: npm-oidc-api-openapi.yml
  format: yaml
  label: npm OIDC API
  slug: npm-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-oidc-api-openapi.yml
- filename: npm-tokens-api-openapi.yml
  format: yaml
  label: npm Tokens API
  slug: npm-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npm/openapi/npm-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: npmjs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: npmjs.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 06:08:58 2027 GMT
  host: www.npmjs.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 11:16:47 2027 GMT
  host: registry.npmjs.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 26 15:41:50 2027 GMT
  host: blog.npmjs.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: npm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for npm, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: npm
provider_slug: npm
slug: npm-domain-security
source_filename: npm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.npmjs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:08:58 2027 GMT\n  hsts: null\n- host: registry.npmjs.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:16:47 2027 GMT\n  hsts: false\n- host: blog.npmjs.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:41:50 2027 GMT\n  hsts: false\ndomains:\n- domain: npmjs.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: npmjs.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/npm/security/npm-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Packages
- JavaScript
- Node.js
- Package Management
- Registry
- Security
- Developer Tools
- npm
---
