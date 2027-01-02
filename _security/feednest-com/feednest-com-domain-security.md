---
api_specs:
- filename: feednest-com-ai-api-openapi.yml
  format: yaml
  label: FeedNest AI API
  slug: feednest-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-ai-api-openapi.yml
- filename: feednest-com-articles-api-openapi.yml
  format: yaml
  label: FeedNest Articles API
  slug: feednest-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-articles-api-openapi.yml
- filename: feednest-com-feeds-api-openapi.yml
  format: yaml
  label: FeedNest Feeds API
  slug: feednest-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-feeds-api-openapi.yml
- filename: feednest-com-folders-api-openapi.yml
  format: yaml
  label: FeedNest Folders API
  slug: feednest-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-folders-api-openapi.yml
- filename: feednest-com-health-api-openapi.yml
  format: yaml
  label: FeedNest Health API
  slug: feednest-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-health-api-openapi.yml
- filename: feednest-com-highlights-api-openapi.yml
  format: yaml
  label: FeedNest Highlights API
  slug: feednest-com-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-highlights-api-openapi.yml
- filename: feednest-com-notes-api-openapi.yml
  format: yaml
  label: FeedNest Notes API
  slug: feednest-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-notes-api-openapi.yml
- filename: feednest-com-output-feeds-api-openapi.yml
  format: yaml
  label: FeedNest Output Feeds API
  slug: feednest-com-output-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-output-feeds-api-openapi.yml
- filename: feednest-com-saved-api-openapi.yml
  format: yaml
  label: FeedNest Saved API
  slug: feednest-com-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-saved-api-openapi.yml
- filename: feednest-com-stats-api-openapi.yml
  format: yaml
  label: FeedNest Stats API
  slug: feednest-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-stats-api-openapi.yml
- filename: feednest-com-tags-api-openapi.yml
  format: yaml
  label: FeedNest Tags API
  slug: feednest-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feednest-com/openapi/feednest-com-tags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: feednest.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 19:41:32 2027 GMT
  host: www.feednest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 12:22:57 2027 GMT
  host: docs.feednest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 08:28:42 2027 GMT
  host: feednest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FeedNest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FeedNest, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FeedNest
provider_slug: feednest-com
slug: feednest-com-domain-security
source_filename: feednest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.feednest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:41:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.feednest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:22:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: feednest.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:28:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feednest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feednest-com/security/feednest-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- Aggregation
- Privacy
- Productivity
- Company
---
