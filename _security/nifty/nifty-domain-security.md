---
api_specs:
- filename: nifty-authentication-api-openapi.yml
  format: yaml
  label: Nifty Authentication API
  slug: nifty-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-authentication-api-openapi.yml
- filename: nifty-documents-api-openapi.yml
  format: yaml
  label: Nifty Documents API
  slug: nifty-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-documents-api-openapi.yml
- filename: nifty-files-api-openapi.yml
  format: yaml
  label: Nifty Files API
  slug: nifty-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-files-api-openapi.yml
- filename: nifty-folders-api-openapi.yml
  format: yaml
  label: Nifty Folders API
  slug: nifty-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-folders-api-openapi.yml
- filename: nifty-members-api-openapi.yml
  format: yaml
  label: Nifty Members API
  slug: nifty-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-members-api-openapi.yml
- filename: nifty-milestones-api-openapi.yml
  format: yaml
  label: Nifty Milestones API
  slug: nifty-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-milestones-api-openapi.yml
- filename: nifty-projects-api-openapi.yml
  format: yaml
  label: Nifty Projects API
  slug: nifty-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-projects-api-openapi.yml
- filename: nifty-tasks-api-openapi.yml
  format: yaml
  label: Nifty Tasks API
  slug: nifty-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-tasks-api-openapi.yml
- filename: nifty-webhooks-api-openapi.yml
  format: yaml
  label: Nifty Webhooks API
  slug: nifty-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nifty/openapi/nifty-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: niftypm.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: niftypm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: developers.niftypm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: openapi.niftypm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nifty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nifty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nifty
provider_slug: nifty
slug: nifty-domain-security
source_filename: nifty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: niftypm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.niftypm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: openapi.niftypm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: niftypm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nifty/security/nifty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Task Management
- Collaboration
- Productivity
- Roadmaps
- Team Workspace
---
