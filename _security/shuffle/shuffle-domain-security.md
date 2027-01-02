---
api_specs:
- filename: shuffle-administration-api-openapi.yml
  format: yaml
  label: Shuffle Administration API
  slug: shuffle-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-administration-api-openapi.yml
- filename: shuffle-apps-api-openapi.yml
  format: yaml
  label: Shuffle Apps API
  slug: shuffle-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-apps-api-openapi.yml
- filename: shuffle-datastore-api-openapi.yml
  format: yaml
  label: Shuffle Datastore API
  slug: shuffle-datastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-datastore-api-openapi.yml
- filename: shuffle-files-api-openapi.yml
  format: yaml
  label: Shuffle Files API
  slug: shuffle-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-files-api-openapi.yml
- filename: shuffle-notifications-api-openapi.yml
  format: yaml
  label: Shuffle Notifications API
  slug: shuffle-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-notifications-api-openapi.yml
- filename: shuffle-organizations-api-openapi.yml
  format: yaml
  label: Shuffle Organizations API
  slug: shuffle-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-organizations-api-openapi.yml
- filename: shuffle-triggers-api-openapi.yml
  format: yaml
  label: Shuffle Triggers API
  slug: shuffle-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-triggers-api-openapi.yml
- filename: shuffle-users-api-openapi.yml
  format: yaml
  label: Shuffle Users API
  slug: shuffle-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-users-api-openapi.yml
- filename: shuffle-workflows-api-openapi.yml
  format: yaml
  label: Shuffle Workflows API
  slug: shuffle-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shuffle/openapi/shuffle-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: shuffler.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  3 12:21:42 2027 GMT
  host: shuffler.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shuffle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shuffle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shuffle
provider_slug: shuffle
slug: shuffle-domain-security
source_filename: shuffle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shuffler.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:21:42 2027 GMT\n  hsts: false\ndomains:\n- domain: shuffler.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shuffle/security/shuffle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Security
- Workflows
- Automation
- SOAR
- Orchestration
- Open Source
---
