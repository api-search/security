---
api_specs:
- filename: mparticle-data-plan-api-openapi.yml
  format: yaml
  label: mParticle Data Plan API
  slug: mparticle-data-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-data-plan-api-openapi.yml
- filename: mparticle-data-plan-version-api-openapi.yml
  format: yaml
  label: mParticle Data Plan Version API
  slug: mparticle-data-plan-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-data-plan-version-api-openapi.yml
- filename: mparticle-events-api-openapi.yml
  format: yaml
  label: mParticle Events API
  slug: mparticle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-events-api-openapi.yml
- filename: mparticle-identify-api-openapi.yml
  format: yaml
  label: mParticle Identify API
  slug: mparticle-identify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-identify-api-openapi.yml
- filename: mparticle-login-api-openapi.yml
  format: yaml
  label: mParticle Login API
  slug: mparticle-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-login-api-openapi.yml
- filename: mparticle-logout-api-openapi.yml
  format: yaml
  label: mParticle Logout API
  slug: mparticle-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-logout-api-openapi.yml
- filename: mparticle-modify-api-openapi.yml
  format: yaml
  label: mParticle Modify API
  slug: mparticle-modify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mparticle/openapi/mparticle-modify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:security@mparticle.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mparticle.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  8 03:53:02 2027 GMT
  host: www.mparticle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 16:21:54 2027 GMT
  host: docs.mparticle.com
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
- cert_expires: Mar  1 02:33:07 2027 GMT
  host: api.mparticle.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: mParticle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mParticle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: mParticle
provider_slug: mparticle
slug: mparticle-domain-security
source_filename: mparticle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mparticle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:53:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mparticle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 16:21:54 2027 GMT\n  hsts: false\n- host: api.mparticle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:33:07 2027 GMT\n  hsts: null\ndomains:\n- domain: mparticle.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@mparticle.com\"\n \
  \ spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mparticle/security/mparticle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Data Platform
- CDP
- Analytics
- Identity Resolution
- Audiences
- Data Pipeline
- Marketing Data
- Event Streaming
- Data Governance
---
