---
api_specs:
- filename: brainfish-agents-api-openapi.yml
  format: yaml
  label: Brainfish Agents API
  slug: brainfish-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-agents-api-openapi.yml
- filename: brainfish-analytics-api-openapi.yml
  format: yaml
  label: Brainfish Analytics API
  slug: brainfish-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-analytics-api-openapi.yml
- filename: brainfish-authentication-api-openapi.yml
  format: yaml
  label: Brainfish Authentication API
  slug: brainfish-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-authentication-api-openapi.yml
- filename: brainfish-catalogs-api-openapi.yml
  format: yaml
  label: Brainfish Catalogs API
  slug: brainfish-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-catalogs-api-openapi.yml
- filename: brainfish-collections-api-openapi.yml
  format: yaml
  label: Brainfish Collections API
  slug: brainfish-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-collections-api-openapi.yml
- filename: brainfish-conversations-api-openapi.yml
  format: yaml
  label: Brainfish Conversations API
  slug: brainfish-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-conversations-api-openapi.yml
- filename: brainfish-documents-api-openapi.yml
  format: yaml
  label: Brainfish Documents API
  slug: brainfish-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-documents-api-openapi.yml
- filename: brainfish-sessions-api-openapi.yml
  format: yaml
  label: Brainfish Sessions API
  slug: brainfish-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-sessions-api-openapi.yml
- filename: brainfish-users-api-openapi.yml
  format: yaml
  label: Brainfish Users API
  slug: brainfish-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainfish/openapi/brainfish-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brainfishai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: brainfi.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - stripe
hosts:
- cert_expires: Mar  8 03:09:00 2027 GMT
  host: www.brainfishai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  6 20:18:06 2027 GMT
  host: docs.brainfi.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 00:09:43 2027 GMT
  host: api.brainfi.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brainfish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brainfish, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Brainfish
provider_slug: brainfish
slug: brainfish-domain-security
source_filename: brainfish-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brainfishai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 03:09:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.brainfi.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 20:18:06 2027 GMT\n  hsts: null\n- host: api.brainfi.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  2 00:09:43 2027 GMT\n  hsts: null\ndomains:\n- domain: brainfishai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: brainfi.sh\n\
  \  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brainfish/security/brainfish-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Customer Service
- Knowledge Base
- Help Desk
- Agents
- Support Automation
- Software-as-a-Service
---
