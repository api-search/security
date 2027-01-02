---
api_specs:
- filename: phantombuster-agent-api-openapi.yml
  format: yaml
  label: Phantombuster Agent API
  slug: phantombuster-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-agent-api-openapi.yml
- filename: phantombuster-agents-api-openapi.yml
  format: yaml
  label: Phantombuster Agents API
  slug: phantombuster-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-agents-api-openapi.yml
- filename: phantombuster-ai-api-openapi.yml
  format: yaml
  label: Phantombuster AI API
  slug: phantombuster-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-ai-api-openapi.yml
- filename: phantombuster-branches-api-openapi.yml
  format: yaml
  label: Phantombuster Branches API
  slug: phantombuster-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-branches-api-openapi.yml
- filename: phantombuster-brightdata-api-openapi.yml
  format: yaml
  label: Phantombuster Brightdata API
  slug: phantombuster-brightdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-brightdata-api-openapi.yml
- filename: phantombuster-buyerspersonas-api-openapi.yml
  format: yaml
  label: Phantombuster Buyers Personas API
  slug: phantombuster-buyerspersonas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-buyerspersonas-api-openapi.yml
- filename: phantombuster-captcha-api-openapi.yml
  format: yaml
  label: Phantombuster Captcha API
  slug: phantombuster-captcha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-captcha-api-openapi.yml
- filename: phantombuster-containers-api-openapi.yml
  format: yaml
  label: Phantombuster Containers API
  slug: phantombuster-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-containers-api-openapi.yml
- filename: phantombuster-icps-api-openapi.yml
  format: yaml
  label: Phantombuster Icps API
  slug: phantombuster-icps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-icps-api-openapi.yml
- filename: phantombuster-identities-api-openapi.yml
  format: yaml
  label: Phantombuster Identities API
  slug: phantombuster-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-identities-api-openapi.yml
- filename: phantombuster-location-api-openapi.yml
  format: yaml
  label: Phantombuster Location API
  slug: phantombuster-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-location-api-openapi.yml
- filename: phantombuster-org-storage-api-openapi.yml
  format: yaml
  label: Phantombuster Org Storage API
  slug: phantombuster-org-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-org-storage-api-openapi.yml
- filename: phantombuster-orgs-api-openapi.yml
  format: yaml
  label: Phantombuster Orgs API
  slug: phantombuster-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-orgs-api-openapi.yml
- filename: phantombuster-scoring-api-openapi.yml
  format: yaml
  label: Phantombuster Scoring API
  slug: phantombuster-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-scoring-api-openapi.yml
- filename: phantombuster-script-api-openapi.yml
  format: yaml
  label: Phantombuster Script API
  slug: phantombuster-script-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-script-api-openapi.yml
- filename: phantombuster-scripts-api-openapi.yml
  format: yaml
  label: Phantombuster Scripts API
  slug: phantombuster-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-scripts-api-openapi.yml
- filename: phantombuster-user-api-openapi.yml
  format: yaml
  label: Phantombuster User API
  slug: phantombuster-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-user-api-openapi.yml
- filename: phantombuster-users-api-openapi.yml
  format: yaml
  label: Phantombuster Users API
  slug: phantombuster-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phantombuster/openapi/phantombuster-users-api-openapi.yml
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
  domain: phantombuster.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: phantombuster.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 21:58:31 2027 GMT
  host: hub.phantombuster.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.phantombuster.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Phantombuster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phantombuster, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Phantombuster
provider_slug: phantombuster
slug: phantombuster-domain-security
source_filename: phantombuster-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phantombuster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\n- host: hub.phantombuster.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:58:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.phantombuster.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: phantombuster.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phantombuster/security/phantombuster-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Automation
- Sales
- Lead Generation
- Web Scraping
- Data Enrichment
---
