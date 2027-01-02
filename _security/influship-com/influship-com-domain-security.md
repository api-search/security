---
api_specs:
- filename: influship-com-creator-emails-api-openapi.yml
  format: yaml
  label: Influship Creator Emails API
  slug: influship-com-creator-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-creator-emails-api-openapi.yml
- filename: influship-com-creators-api-openapi.yml
  format: yaml
  label: Influship Creators API
  slug: influship-com-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-creators-api-openapi.yml
- filename: influship-com-live-scraping-api-openapi.yml
  format: yaml
  label: Influship Live Scraping API
  slug: influship-com-live-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-live-scraping-api-openapi.yml
- filename: influship-com-posts-api-openapi.yml
  format: yaml
  label: Influship Posts API
  slug: influship-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-posts-api-openapi.yml
- filename: influship-com-profiles-api-openapi.yml
  format: yaml
  label: Influship Profiles API
  slug: influship-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-profiles-api-openapi.yml
- filename: influship-com-ready-api-openapi.yml
  format: yaml
  label: Influship Ready API
  slug: influship-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-ready-api-openapi.yml
- filename: influship-com-search-api-openapi.yml
  format: yaml
  label: Influship Search API
  slug: influship-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-search-api-openapi.yml
- filename: influship-com-shortlists-api-openapi.yml
  format: yaml
  label: Influship Shortlists API
  slug: influship-com-shortlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-shortlists-api-openapi.yml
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
  dnssec_validated: true
  domain: influship.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 04:53:55 2027 GMT
  host: www.influship.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:43:41 2027 GMT
  host: docs.influship.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 09:30:20 2027 GMT
  host: api.influship.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Influship Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Influship, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Influship
provider_slug: influship-com
slug: influship-com-domain-security
source_filename: influship-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.influship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 04:53:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.influship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.influship.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:30:20 2027 GMT\n  hsts: null\ndomains:\n- domain: influship.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/influship-com/security/influship-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Influencer Marketing
- Creator Search
- Data Analytics
- Marketing
---
