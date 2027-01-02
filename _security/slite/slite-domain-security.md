---
api_specs:
- filename: slite-ask-api-openapi.yml
  format: yaml
  label: Slite Ask API
  slug: slite-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-ask-api-openapi.yml
- filename: slite-groups-api-openapi.yml
  format: yaml
  label: Slite Groups API
  slug: slite-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-groups-api-openapi.yml
- filename: slite-knowledge-management-api-openapi.yml
  format: yaml
  label: Slite Knowledge Management API
  slug: slite-knowledge-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-knowledge-management-api-openapi.yml
- filename: slite-me-api-openapi.yml
  format: yaml
  label: Slite Me API
  slug: slite-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-me-api-openapi.yml
- filename: slite-notes-api-openapi.yml
  format: yaml
  label: Slite Notes API
  slug: slite-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-notes-api-openapi.yml
- filename: slite-search-notes-api-openapi.yml
  format: yaml
  label: Slite Search Notes API
  slug: slite-search-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-search-notes-api-openapi.yml
- filename: slite-users-api-openapi.yml
  format: yaml
  label: Slite Users API
  slug: slite-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slite/openapi/slite-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: slite.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - google
  - openai
hosts:
- cert_expires: Jan 17 11:58:32 2027 GMT
  host: www.slite.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 12:45:50 2027 GMT
  host: developers.slite.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 11:58:32 2027 GMT
  host: api.slite.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Slite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Slite
provider_slug: slite
slug: slite-domain-security
source_filename: slite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.slite.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:58:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.slite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:45:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.slite.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:58:32 2027 GMT\n  hsts: null\ndomains:\n- domain: slite.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n\
  \  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slite/security/slite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Documentation
- Knowledge Base
- Collaboration
- Notes
- Team
- Asynchronous Work
- Artificial Intelligence
- Search
- Knowledge Management
---
