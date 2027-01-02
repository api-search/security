---
api_specs:
- filename: geniffy-com-account-api-openapi.yml
  format: yaml
  label: Geniffy Account API
  slug: geniffy-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-account-api-openapi.yml
- filename: geniffy-com-admin-api-openapi.yml
  format: yaml
  label: Geniffy Admin API
  slug: geniffy-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-admin-api-openapi.yml
- filename: geniffy-com-developer-api-api-openapi.yml
  format: yaml
  label: Geniffy Developer API
  slug: geniffy-com-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-developer-api-api-openapi.yml
- filename: geniffy-com-docs-api-openapi.yml
  format: yaml
  label: Geniffy Docs API
  slug: geniffy-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-docs-api-openapi.yml
- filename: geniffy-com-genify-backend-api-openapi.yml
  format: yaml
  label: Geniffy Genify Backend API
  slug: geniffy-com-genify-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-genify-backend-api-openapi.yml
- filename: geniffy-com-health-api-openapi.yml
  format: yaml
  label: Geniffy Health API
  slug: geniffy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-health-api-openapi.yml
- filename: geniffy-com-infrastructure-api-openapi.yml
  format: yaml
  label: Geniffy Infrastructure API
  slug: geniffy-com-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-infrastructure-api-openapi.yml
- filename: geniffy-com-memory-app-api-openapi.yml
  format: yaml
  label: Geniffy Memory app API
  slug: geniffy-com-memory-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-memory-app-api-openapi.yml
- filename: geniffy-com-payments-api-openapi.yml
  format: yaml
  label: Geniffy Payments API
  slug: geniffy-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-payments-api-openapi.yml
- filename: geniffy-com-support-api-openapi.yml
  format: yaml
  label: Geniffy Support API
  slug: geniffy-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-support-api-openapi.yml
- filename: geniffy-com-users-api-openapi.yml
  format: yaml
  label: Geniffy Users API
  slug: geniffy-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-users-api-openapi.yml
- filename: geniffy-com-waitlist-api-openapi.yml
  format: yaml
  label: Geniffy Waitlist API
  slug: geniffy-com-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geniffy-com/openapi/geniffy-com-waitlist-api-openapi.yml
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
  domain: geniffy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: geniffy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: docs.geniffy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: api.geniffy.com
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
name: Geniffy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geniffy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Geniffy
provider_slug: geniffy-com
slug: geniffy-com-domain-security
source_filename: geniffy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geniffy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.geniffy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.geniffy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geniffy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geniffy-com/security/geniffy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Infrastructure
- Platform
- Enterprise
---
