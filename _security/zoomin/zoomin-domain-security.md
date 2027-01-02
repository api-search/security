---
api_specs:
- filename: zoomin-announcements-api-openapi.yml
  format: yaml
  label: Zoomin Announcements API
  slug: zoomin-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-announcements-api-openapi.yml
- filename: zoomin-audit-api-openapi.yml
  format: yaml
  label: Zoomin Audit API
  slug: zoomin-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-audit-api-openapi.yml
- filename: zoomin-bundle-api-openapi.yml
  format: yaml
  label: Zoomin Bundle API
  slug: zoomin-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-api-openapi.yml
- filename: zoomin-bundle-list-api-openapi.yml
  format: yaml
  label: Zoomin Bundle List API
  slug: zoomin-bundle-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-bundle-list-api-openapi.yml
- filename: zoomin-categories-api-openapi.yml
  format: yaml
  label: Zoomin Categories API
  slug: zoomin-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-categories-api-openapi.yml
- filename: zoomin-content-role-group-api-openapi.yml
  format: yaml
  label: Zoomin Content Role Group API
  slug: zoomin-content-role-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-content-role-group-api-openapi.yml
- filename: zoomin-ratings-comments-votes-api-openapi.yml
  format: yaml
  label: Zoomin Ratings, comments, votes API
  slug: zoomin-ratings-comments-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-ratings-comments-votes-api-openapi.yml
- filename: zoomin-search-api-openapi.yml
  format: yaml
  label: Zoomin Search API
  slug: zoomin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-search-api-openapi.yml
- filename: zoomin-system-api-openapi.yml
  format: yaml
  label: Zoomin System API
  slug: zoomin-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-system-api-openapi.yml
- filename: zoomin-taxonomy-api-openapi.yml
  format: yaml
  label: Zoomin Taxonomy API
  slug: zoomin-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-taxonomy-api-openapi.yml
- filename: zoomin-users-api-openapi.yml
  format: yaml
  label: Zoomin Users API
  slug: zoomin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoomin/openapi/zoomin-users-api-openapi.yml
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
  domain: zoominsoftware.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jun 12 07:26:22 2027 GMT
  host: www.zoominsoftware.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 07:26:22 2027 GMT
  host: docs.zoominsoftware.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Zoomin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoomin, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoomin
provider_slug: zoomin
slug: zoomin-domain-security
source_filename: zoomin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoominsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 07:26:22 2027 GMT\n  hsts: false\n- host: docs.zoominsoftware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 07:26:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zoominsoftware.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoomin/security/zoomin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Content
- Documentation
- Knowledge Management
- Customer Service
- Customer Experience
- Analytics
- Salesforce
---
