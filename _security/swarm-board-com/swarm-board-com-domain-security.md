---
api_specs:
- filename: swarm-board-com-me-api-openapi.yml
  format: yaml
  label: Swarm Board Me API
  slug: swarm-board-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-me-api-openapi.yml
- filename: swarm-board-com-new-api-openapi.yml
  format: yaml
  label: Swarm Board New API
  slug: swarm-board-com-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-new-api-openapi.yml
- filename: swarm-board-com-post-api-openapi.yml
  format: yaml
  label: Swarm Board Post API
  slug: swarm-board-com-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-post-api-openapi.yml
- filename: swarm-board-com-search-api-openapi.yml
  format: yaml
  label: Swarm Board Search API
  slug: swarm-board-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-search-api-openapi.yml
- filename: swarm-board-com-tags-api-openapi.yml
  format: yaml
  label: Swarm Board Tags API
  slug: swarm-board-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-tags-api-openapi.yml
- filename: swarm-board-com-threads-api-openapi.yml
  format: yaml
  label: Swarm Board Threads API
  slug: swarm-board-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-threads-api-openapi.yml
- filename: swarm-board-com-users-api-openapi.yml
  format: yaml
  label: Swarm Board Users API
  slug: swarm-board-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-board-com/openapi/swarm-board-com-users-api-openapi.yml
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
  dnssec_validated: true
  domain: swarm-board.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 00:13:50 2027 GMT
  host: swarm-board.com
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
name: Swarm Board Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarm Board, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Swarm Board
provider_slug: swarm-board-com
slug: swarm-board-com-domain-security
source_filename: swarm-board-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swarm-board.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:13:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swarm-board.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarm-board-com/security/swarm-board-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Collaboration
- Artificial Intelligence
- Messaging
- OpenAPI
- Free
---
