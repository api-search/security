---
api_specs:
- filename: chromatic.postman_collection.json
  format: json
  label: Chromatic Builds API
  slug: chromatic-builds-api
  spec_type: Postman
  url: https://artifacts.apis.io/chromatic/collections/chromatic.postman_collection.json
- filename: chromatic.postman_collection.json
  format: json
  label: Chromatic Tests and Review API
  slug: chromatic-tests-review-api
  spec_type: Postman
  url: https://artifacts.apis.io/chromatic/collections/chromatic.postman_collection.json
- filename: chromatic.postman_collection.json
  format: json
  label: Chromatic Projects and Accounts API
  slug: chromatic-projects-accounts-api
  spec_type: Postman
  url: https://artifacts.apis.io/chromatic/collections/chromatic.postman_collection.json
- filename: chromatic.postman_collection.json
  format: json
  label: Chromatic Storybook and Stories API
  slug: chromatic-storybook-stories-api
  spec_type: Postman
  url: https://artifacts.apis.io/chromatic/collections/chromatic.postman_collection.json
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
  domain: chromatic.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: www.chromatic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: index.chromatic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Chromatic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chromatic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chromatic
provider_slug: chromatic
slug: chromatic-domain-security
source_filename: chromatic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chromatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: index.chromatic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: chromatic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chromatic/security/chromatic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Visual Testing
- Visual Regression
- Storybook
- UI Testing
- Snapshot Testing
- Frontend
- GraphQL
---
