---
api_specs:
- filename: chronogg-attributions-api-openapi.yml
  format: yaml
  label: Chronogg Attributions API
  slug: chronogg-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-attributions-api-openapi.yml
- filename: chronogg-bounties-api-openapi.yml
  format: yaml
  label: Chronogg Bounties API
  slug: chronogg-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-bounties-api-openapi.yml
- filename: chronogg-chronogg-api-api-openapi.yml
  format: yaml
  label: Chronogg Chronogg API
  slug: chronogg-chronogg-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-chronogg-api-api-openapi.yml
- filename: chronogg-code-api-openapi.yml
  format: yaml
  label: Chronogg Code API
  slug: chronogg-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-code-api-openapi.yml
- filename: chronogg-complete-reward-api-openapi.yml
  format: yaml
  label: Chronogg Complete Reward API
  slug: chronogg-complete-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-complete-reward-api-openapi.yml
- filename: chronogg-event-api-openapi.yml
  format: yaml
  label: Chronogg Event API
  slug: chronogg-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-event-api-openapi.yml
- filename: chronogg-manage-api-openapi.yml
  format: yaml
  label: Chronogg Manage API
  slug: chronogg-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-manage-api-openapi.yml
- filename: chronogg-member-api-openapi.yml
  format: yaml
  label: Chronogg Member API
  slug: chronogg-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-member-api-openapi.yml
- filename: chronogg-player-api-openapi.yml
  format: yaml
  label: Chronogg Player API
  slug: chronogg-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-player-api-openapi.yml
- filename: chronogg-rewards-api-openapi.yml
  format: yaml
  label: Chronogg Rewards API
  slug: chronogg-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chronogg/openapi/chronogg-rewards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nexus.gg
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 10 11:28:25 2027 GMT
  host: www.nexus.gg
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 02:28:10 2027 GMT
  host: docs.nexus.gg
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.nexus.gg
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chronogg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chronogg, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chronogg
provider_slug: chronogg
slug: chronogg-domain-security
source_filename: chronogg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nexus.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:28:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nexus.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:28:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nexus.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nexus.gg\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chronogg/security/chronogg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
