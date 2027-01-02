---
api_specs:
- filename: jennipro-com-account-api-openapi.yml
  format: yaml
  label: JENNi Account API
  slug: jennipro-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-account-api-openapi.yml
- filename: jennipro-com-brand-portal-api-openapi.yml
  format: yaml
  label: JENNi Brand portal API
  slug: jennipro-com-brand-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-brand-portal-api-openapi.yml
- filename: jennipro-com-catalog-api-openapi.yml
  format: yaml
  label: JENNi Catalog API
  slug: jennipro-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-catalog-api-openapi.yml
- filename: jennipro-com-channel-api-openapi.yml
  format: yaml
  label: JENNi Channel API
  slug: jennipro-com-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-channel-api-openapi.yml
- filename: jennipro-com-events-api-openapi.yml
  format: yaml
  label: JENNi Events API
  slug: jennipro-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-events-api-openapi.yml
- filename: jennipro-com-inventory-api-openapi.yml
  format: yaml
  label: JENNi Inventory API
  slug: jennipro-com-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-inventory-api-openapi.yml
- filename: jennipro-com-portal-api-openapi.yml
  format: yaml
  label: JENNi Portal API
  slug: jennipro-com-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-portal-api-openapi.yml
- filename: jennipro-com-retailers-api-openapi.yml
  format: yaml
  label: JENNi Retailers API
  slug: jennipro-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-retailers-api-openapi.yml
- filename: jennipro-com-runs-api-openapi.yml
  format: yaml
  label: JENNi Runs API
  slug: jennipro-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-runs-api-openapi.yml
- filename: jennipro-com-service-api-openapi.yml
  format: yaml
  label: JENNi Service API
  slug: jennipro-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-service-api-openapi.yml
- filename: jennipro-com-stores-api-openapi.yml
  format: yaml
  label: JENNi Stores API
  slug: jennipro-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-stores-api-openapi.yml
- filename: jennipro-com-webhooks-api-openapi.yml
  format: yaml
  label: JENNi Webhooks API
  slug: jennipro-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jennipro-com/openapi/jennipro-com-webhooks-api-openapi.yml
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
  domain: jennipro.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: jennipro.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 03:47:19 2027 GMT
  host: jennipro.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 12:49:02 2027 GMT
  host: prod.jennipro.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 12:52:22 2027 GMT
  host: dev.jennipro.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JENNi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JENNi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: JENNi
provider_slug: jennipro-com
slug: jennipro-com-domain-security
source_filename: jennipro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jennipro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:47:19 2027 GMT\n  hsts: false\n- host: prod.jennipro.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:49:02 2027 GMT\n  hsts: null\n- host: dev.jennipro.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:52:22 2027 GMT\n  hsts: null\ndomains:\n- domain: jennipro.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: jennipro.net\n  dnssec: true\n  dnssec_validated: true\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jennipro-com/security/jennipro-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Inventory
- Retail
- Supply Chain
- Marketplace
---
