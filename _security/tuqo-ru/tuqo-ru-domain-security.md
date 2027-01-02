---
api_specs:
- filename: tuqo-ru-access-api-openapi.yml
  format: yaml
  label: Tuqo Access API
  slug: tuqo-ru-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-access-api-openapi.yml
- filename: tuqo-ru-autoreply-api-openapi.yml
  format: yaml
  label: Tuqo Autoreply API
  slug: tuqo-ru-autoreply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-autoreply-api-openapi.yml
- filename: tuqo-ru-blobs-api-openapi.yml
  format: yaml
  label: Tuqo Blobs API
  slug: tuqo-ru-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-blobs-api-openapi.yml
- filename: tuqo-ru-content-api-openapi.yml
  format: yaml
  label: Tuqo Content API
  slug: tuqo-ru-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-content-api-openapi.yml
- filename: tuqo-ru-deploys-api-openapi.yml
  format: yaml
  label: Tuqo Deploys API
  slug: tuqo-ru-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-deploys-api-openapi.yml
- filename: tuqo-ru-domains-api-openapi.yml
  format: yaml
  label: Tuqo Domains API
  slug: tuqo-ru-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-domains-api-openapi.yml
- filename: tuqo-ru-forms-api-openapi.yml
  format: yaml
  label: Tuqo Forms API
  slug: tuqo-ru-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-forms-api-openapi.yml
- filename: tuqo-ru-git-api-openapi.yml
  format: yaml
  label: Tuqo Git API
  slug: tuqo-ru-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-git-api-openapi.yml
- filename: tuqo-ru-members-api-openapi.yml
  format: yaml
  label: Tuqo Members API
  slug: tuqo-ru-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-members-api-openapi.yml
- filename: tuqo-ru-sites-api-openapi.yml
  format: yaml
  label: Tuqo Sites API
  slug: tuqo-ru-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-sites-api-openapi.yml
- filename: tuqo-ru-stats-api-openapi.yml
  format: yaml
  label: Tuqo Stats API
  slug: tuqo-ru-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-stats-api-openapi.yml
- filename: tuqo-ru-trash-api-openapi.yml
  format: yaml
  label: Tuqo Trash API
  slug: tuqo-ru-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-trash-api-openapi.yml
- filename: tuqo-ru-whoami-api-openapi.yml
  format: yaml
  label: Tuqo Whoami API
  slug: tuqo-ru-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuqo-ru/openapi/tuqo-ru-whoami-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tuqo.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 14:11:55 2027 GMT
  host: tuqo.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 21:05:27 2027 GMT
  host: api.tuqo.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tuqo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tuqo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tuqo
provider_slug: tuqo-ru
slug: tuqo-ru-domain-security
source_filename: tuqo-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tuqo.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 14:11:55 2027 GMT\n  hsts: false\n- host: api.tuqo.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:05:27 2027 GMT\n  hsts: false\ndomains:\n- domain: tuqo.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tuqo-ru/security/tuqo-ru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hosting
- Static Sites
- AI Integration
- Forms
- Deployment
---
