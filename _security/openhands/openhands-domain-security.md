---
api_specs:
- filename: openhands-add-git-providers-api-openapi.yml
  format: yaml
  label: OpenHands Add Git Providers API
  slug: openhands-add-git-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-add-git-providers-api-openapi.yml
- filename: openhands-alive-api-openapi.yml
  format: yaml
  label: OpenHands Alive API
  slug: openhands-alive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-alive-api-openapi.yml
- filename: openhands-conversations-api-openapi.yml
  format: yaml
  label: OpenHands Conversations API
  slug: openhands-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-conversations-api-openapi.yml
- filename: openhands-health-api-openapi.yml
  format: yaml
  label: OpenHands Health API
  slug: openhands-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-health-api-openapi.yml
- filename: openhands-options-api-openapi.yml
  format: yaml
  label: OpenHands Options API
  slug: openhands-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-options-api-openapi.yml
- filename: openhands-reset-settings-api-openapi.yml
  format: yaml
  label: OpenHands Reset Settings API
  slug: openhands-reset-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-reset-settings-api-openapi.yml
- filename: openhands-secrets-api-openapi.yml
  format: yaml
  label: OpenHands Secrets API
  slug: openhands-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-secrets-api-openapi.yml
- filename: openhands-settings-api-openapi.yml
  format: yaml
  label: OpenHands Settings API
  slug: openhands-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-settings-api-openapi.yml
- filename: openhands-unset-provider-tokens-api-openapi.yml
  format: yaml
  label: OpenHands Unset Provider Tokens API
  slug: openhands-unset-provider-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-unset-provider-tokens-api-openapi.yml
- filename: openhands-user-api-openapi.yml
  format: yaml
  label: OpenHands User API
  slug: openhands-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhands/openapi/openhands-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: openhands.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: all-hands.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Feb 21 16:49:57 2027 GMT
  host: www.openhands.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 14:01:06 2027 GMT
  host: app.all-hands.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenHands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenHands, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OpenHands
provider_slug: openhands
slug: openhands-domain-security
source_filename: openhands-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openhands.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:49:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.all-hands.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:01:06 2027 GMT\n  hsts: false\ndomains:\n- domain: openhands.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: all-hands.dev\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openhands/security/openhands-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Agents
- Autonomous
- Open Source
- Developer Tools
- Software Engineering
- Code Generation
---
