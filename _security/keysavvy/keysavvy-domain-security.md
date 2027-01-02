---
api_specs:
- filename: keysavvy-authentication-api-openapi.yml
  format: yaml
  label: KeySavvy Authentication API
  slug: keysavvy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-authentication-api-openapi.yml
- filename: keysavvy-deal-documents-api-openapi.yml
  format: yaml
  label: KeySavvy Deal Documents API
  slug: keysavvy-deal-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-deal-documents-api-openapi.yml
- filename: keysavvy-deal-management-api-openapi.yml
  format: yaml
  label: KeySavvy Deal Management API
  slug: keysavvy-deal-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-deal-management-api-openapi.yml
- filename: keysavvy-documents-api-openapi.yml
  format: yaml
  label: KeySavvy Documents API
  slug: keysavvy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-documents-api-openapi.yml
- filename: keysavvy-keysavvy-partner-api-api-openapi.yml
  format: yaml
  label: KeySavvy KeySavvy Partner API
  slug: keysavvy-keysavvy-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-keysavvy-partner-api-api-openapi.yml
- filename: keysavvy-marketplace-management-api-openapi.yml
  format: yaml
  label: KeySavvy Marketplace Management API
  slug: keysavvy-marketplace-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-marketplace-management-api-openapi.yml
- filename: keysavvy-organization-management-api-openapi.yml
  format: yaml
  label: KeySavvy Organization Management API
  slug: keysavvy-organization-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-organization-management-api-openapi.yml
- filename: keysavvy-reporting-api-openapi.yml
  format: yaml
  label: KeySavvy Reporting API
  slug: keysavvy-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-reporting-api-openapi.yml
- filename: keysavvy-user-management-api-openapi.yml
  format: yaml
  label: KeySavvy User Management API
  slug: keysavvy-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-user-management-api-openapi.yml
- filename: keysavvy-vehicle-management-api-openapi.yml
  format: yaml
  label: KeySavvy Vehicle Management API
  slug: keysavvy-vehicle-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-vehicle-management-api-openapi.yml
- filename: keysavvy-webhook-management-api-openapi.yml
  format: yaml
  label: KeySavvy Webhook Management API
  slug: keysavvy-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keysavvy/openapi/keysavvy-webhook-management-api-openapi.yml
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
  domain: keysavvy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: keysavvy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.keysavvy.com
  https: false
  https_record:
    present: false
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.keysavvy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KeySavvy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeySavvy, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: KeySavvy
provider_slug: keysavvy
slug: keysavvy-domain-security
source_filename: keysavvy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keysavvy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: false\n- host: docs.keysavvy.com\n  https_record:\n    present: false\n  https: false\n- host: api.keysavvy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: keysavvy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keysavvy/security/keysavvy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Automotive
- Marketplace
- Fintech
---
