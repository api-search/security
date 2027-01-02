---
api_specs:
- filename: releases-sh-account-api-openapi.yml
  format: yaml
  label: Release Notes Index Account API
  slug: releases-sh-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-account-api-openapi.yml
- filename: releases-sh-authentication-api-openapi.yml
  format: yaml
  label: Release Notes Index Authentication API
  slug: releases-sh-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-authentication-api-openapi.yml
- filename: releases-sh-collections-api-openapi.yml
  format: yaml
  label: Release Notes Index Collections API
  slug: releases-sh-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-collections-api-openapi.yml
- filename: releases-sh-feedback-api-openapi.yml
  format: yaml
  label: Release Notes Index Feedback API
  slug: releases-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-feedback-api-openapi.yml
- filename: releases-sh-listing-api-openapi.yml
  format: yaml
  label: Release Notes Index Listing API
  slug: releases-sh-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-listing-api-openapi.yml
- filename: releases-sh-lookups-api-openapi.yml
  format: yaml
  label: Release Notes Index Lookups API
  slug: releases-sh-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-lookups-api-openapi.yml
- filename: releases-sh-orgs-api-openapi.yml
  format: yaml
  label: Release Notes Index Orgs API
  slug: releases-sh-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-orgs-api-openapi.yml
- filename: releases-sh-overviews-api-openapi.yml
  format: yaml
  label: Release Notes Index Overviews API
  slug: releases-sh-overviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-overviews-api-openapi.yml
- filename: releases-sh-products-api-openapi.yml
  format: yaml
  label: Release Notes Index Products API
  slug: releases-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-products-api-openapi.yml
- filename: releases-sh-recommendations-api-openapi.yml
  format: yaml
  label: Release Notes Index Recommendations API
  slug: releases-sh-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-recommendations-api-openapi.yml
- filename: releases-sh-related-api-openapi.yml
  format: yaml
  label: Release Notes Index Related API
  slug: releases-sh-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-related-api-openapi.yml
- filename: releases-sh-releases-api-openapi.yml
  format: yaml
  label: Release Notes Index Releases API
  slug: releases-sh-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-releases-api-openapi.yml
- filename: releases-sh-search-api-openapi.yml
  format: yaml
  label: Release Notes Index Search API
  slug: releases-sh-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-search-api-openapi.yml
- filename: releases-sh-site-api-openapi.yml
  format: yaml
  label: Release Notes Index Site API
  slug: releases-sh-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-site-api-openapi.yml
- filename: releases-sh-sources-api-openapi.yml
  format: yaml
  label: Release Notes Index Sources API
  slug: releases-sh-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-sources-api-openapi.yml
- filename: releases-sh-stats-api-openapi.yml
  format: yaml
  label: Release Notes Index Stats API
  slug: releases-sh-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-stats-api-openapi.yml
- filename: releases-sh-taxonomy-api-openapi.yml
  format: yaml
  label: Release Notes Index Taxonomy API
  slug: releases-sh-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-taxonomy-api-openapi.yml
- filename: releases-sh-webhooks-api-openapi.yml
  format: yaml
  label: Release Notes Index Webhooks API
  slug: releases-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releases-sh/openapi/releases-sh-webhooks-api-openapi.yml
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
  domain: releases.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 22:13:25 2027 GMT
  host: releases.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:06:41 2027 GMT
  host: api.releases.sh
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Release Notes Index Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Release Notes Index, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Release Notes Index
provider_slug: releases-sh
slug: releases-sh-domain-security
source_filename: releases-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: releases.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:13:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.releases.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:06:41 2027 GMT\n  hsts: false\ndomains:\n- domain: releases.sh\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/releases-sh/security/releases-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Release Notes
- Index
- Open Data
- Automation
---
