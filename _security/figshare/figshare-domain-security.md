---
api_specs:
- filename: figshare-articles-api-openapi.yml
  format: yaml
  label: Figshare Articles API
  slug: figshare-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-articles-api-openapi.yml
- filename: figshare-authors-api-openapi.yml
  format: yaml
  label: Figshare Authors API
  slug: figshare-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-authors-api-openapi.yml
- filename: figshare-collections-api-openapi.yml
  format: yaml
  label: Figshare Collections API
  slug: figshare-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-collections-api-openapi.yml
- filename: figshare-institutions-api-openapi.yml
  format: yaml
  label: Figshare Institutions API
  slug: figshare-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-institutions-api-openapi.yml
- filename: figshare-other-api-openapi.yml
  format: yaml
  label: Figshare Other API
  slug: figshare-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-other-api-openapi.yml
- filename: figshare-profiles-api-openapi.yml
  format: yaml
  label: Figshare Profiles API
  slug: figshare-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-profiles-api-openapi.yml
- filename: figshare-projects-api-openapi.yml
  format: yaml
  label: Figshare Projects API
  slug: figshare-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-projects-api-openapi.yml
- filename: figshare-symplectic-api-openapi.yml
  format: yaml
  label: Figshare Symplectic API
  slug: figshare-symplectic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-symplectic-api-openapi.yml
- filename: figshare-oauth-api-openapi.yml
  format: yaml
  label: Figshare OAUTH API
  slug: figshare-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-oauth-api-openapi.yml
- filename: figshare-altmetric-api-openapi.yml
  format: yaml
  label: Figshare Altmetric API
  slug: figshare-altmetric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figshare/openapi/figshare-altmetric-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "harica.gr"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: figshare.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: figshare.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: docs.figshare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 12 23:59:59 2027 GMT
  host: api.figshare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Figshare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Figshare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Figshare
provider_slug: figshare
slug: figshare-domain-security
source_filename: figshare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: figshare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: false\n- host: docs.figshare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.figshare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: figshare.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"certainly.com\"\n  - 0 issuewild \"harica.gr\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/figshare/security/figshare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Research Data
- Research Repository
- Open Science
- DOI
- Datasets
- Academic
- File Storage
- Open Access
- Figshare
- OAI-PMH
---
