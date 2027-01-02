---
api_specs:
- filename: searchstax-authentication-api-openapi.yml
  format: yaml
  label: SearchStax Authentication API
  slug: searchstax-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-authentication-api-openapi.yml
- filename: searchstax-backup-api-openapi.yml
  format: yaml
  label: SearchStax Backup API
  slug: searchstax-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-backup-api-openapi.yml
- filename: searchstax-deployments-api-openapi.yml
  format: yaml
  label: SearchStax Deployments API
  slug: searchstax-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-deployments-api-openapi.yml
- filename: searchstax-nodes-api-openapi.yml
  format: yaml
  label: SearchStax Nodes API
  slug: searchstax-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-nodes-api-openapi.yml
- filename: searchstax-plans-api-openapi.yml
  format: yaml
  label: SearchStax Plans API
  slug: searchstax-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-plans-api-openapi.yml
- filename: searchstax-usage-api-openapi.yml
  format: yaml
  label: SearchStax Usage API
  slug: searchstax-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstax/openapi/searchstax-usage-api-openapi.yml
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
  domain: searchstax.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: www.searchstax.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: search.searchstax.com
  https: false
  https_record:
    present: false
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: app.searchstax.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SearchStax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SearchStax, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SearchStax
provider_slug: searchstax
slug: searchstax-domain-security
source_filename: searchstax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.searchstax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: false\n- host: search.searchstax.com\n  https_record:\n    present: false\n  https: false\n- host: app.searchstax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: searchstax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchstax/security/searchstax-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Search
- Solr
- Managed Search
- Search Infrastructure
- Full-Text Search
- Site Search
---
