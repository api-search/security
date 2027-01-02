---
api_specs:
- filename: issuu-drafts-api-openapi.yml
  format: yaml
  label: Issuu Drafts API
  slug: issuu-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-drafts-api-openapi.yml
- filename: issuu-oauth-api-openapi.yml
  format: yaml
  label: Issuu OAuth API
  slug: issuu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-oauth-api-openapi.yml
- filename: issuu-publications-api-openapi.yml
  format: yaml
  label: Issuu Publications API
  slug: issuu-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-publications-api-openapi.yml
- filename: issuu-stacks-api-openapi.yml
  format: yaml
  label: Issuu Stacks API
  slug: issuu-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-stacks-api-openapi.yml
- filename: issuu-statistics-api-openapi.yml
  format: yaml
  label: Issuu Statistics API
  slug: issuu-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-statistics-api-openapi.yml
- filename: issuu-user-api-openapi.yml
  format: yaml
  label: Issuu User API
  slug: issuu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-user-api-openapi.yml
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
  domain: issuu.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Mar 18 12:22:07 2027 GMT
  host: issuu.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 12:22:07 2027 GMT
  host: api.issuu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Issuu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Issuu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Issuu
provider_slug: issuu
slug: issuu-domain-security
source_filename: issuu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: issuu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 12:22:07 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.issuu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 12:22:07 2027 GMT\n  hsts: null\ndomains:\n- domain: issuu.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/issuu/security/issuu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Publishing
- Digital Media
- Content Creation
- Marketing
- Education
- Company
---
