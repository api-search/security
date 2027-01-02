---
api_specs:
- filename: widen-acquia-dam-webhooks-api-openapi.yml
  format: yaml
  label: Widen Acquia-DAM-Webhooks API
  slug: widen-acquia-dam-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-acquia-dam-webhooks-api-openapi.yml
- filename: widen-analytics-api-openapi.yml
  format: yaml
  label: Widen Analytics API
  slug: widen-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-analytics-api-openapi.yml
- filename: widen-assets-api-openapi.yml
  format: yaml
  label: Widen Assets API
  slug: widen-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-assets-api-openapi.yml
- filename: widen-attributes-api-openapi.yml
  format: yaml
  label: Widen Attributes API
  slug: widen-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-attributes-api-openapi.yml
- filename: widen-categories-api-openapi.yml
  format: yaml
  label: Widen Categories API
  slug: widen-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-categories-api-openapi.yml
- filename: widen-channels-api-openapi.yml
  format: yaml
  label: Widen Channels API
  slug: widen-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-channels-api-openapi.yml
- filename: widen-collections-api-openapi.yml
  format: yaml
  label: Widen Collections API
  slug: widen-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-collections-api-openapi.yml
- filename: widen-file-formats-api-openapi.yml
  format: yaml
  label: Widen File-Formats API
  slug: widen-file-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-file-formats-api-openapi.yml
- filename: widen-integration-links-api-openapi.yml
  format: yaml
  label: Widen Integration-Links API
  slug: widen-integration-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-integration-links-api-openapi.yml
- filename: widen-metadata-api-openapi.yml
  format: yaml
  label: Widen Metadata API
  slug: widen-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-metadata-api-openapi.yml
- filename: widen-orders-api-openapi.yml
  format: yaml
  label: Widen Orders API
  slug: widen-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-orders-api-openapi.yml
- filename: widen-products-api-openapi.yml
  format: yaml
  label: Widen Products API
  slug: widen-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-products-api-openapi.yml
- filename: widen-search-connector-api-openapi.yml
  format: yaml
  label: Widen Search-Connector API
  slug: widen-search-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-search-connector-api-openapi.yml
- filename: widen-usage-api-openapi.yml
  format: yaml
  label: Widen Usage API
  slug: widen-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-usage-api-openapi.yml
- filename: widen-users-api-openapi.yml
  format: yaml
  label: Widen Users API
  slug: widen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-users-api-openapi.yml
- filename: widen-workflow-app-projects-api-openapi.yml
  format: yaml
  label: Widen Workflow-App-Projects API
  slug: widen-workflow-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-workflow-app-projects-api-openapi.yml
- filename: widen-workflow-webhooks-api-openapi.yml
  format: yaml
  label: Widen Workflow-Webhooks API
  slug: widen-workflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/widen/openapi/widen-workflow-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: acquia.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: widencollective.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: www.acquia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 10 23:59:59 2027 GMT
  host: docs.acquia.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.widencollective.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Widen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Widen, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Widen
provider_slug: widen
slug: widen-domain-security
source_filename: widen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acquia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.acquia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.widencollective.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: acquia.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: widencollective.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/widen/security/widen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Digital Asset Management
- Media
- Assets
- Metadata
- Collection
- Workflows
- Acquia
---
