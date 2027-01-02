---
api_specs:
- filename: anatomy-authentication-api-openapi.yml
  format: yaml
  label: Anatomy Authentication API
  slug: anatomy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-authentication-api-openapi.yml
- filename: anatomy-bank-applications-api-openapi.yml
  format: yaml
  label: Anatomy Bank Applications API
  slug: anatomy-bank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-bank-applications-api-openapi.yml
- filename: anatomy-businesses-api-openapi.yml
  format: yaml
  label: Anatomy Businesses API
  slug: anatomy-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-businesses-api-openapi.yml
- filename: anatomy-checks-api-openapi.yml
  format: yaml
  label: Anatomy Checks API
  slug: anatomy-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-checks-api-openapi.yml
- filename: anatomy-deposits-api-openapi.yml
  format: yaml
  label: Anatomy Deposits API
  slug: anatomy-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-deposits-api-openapi.yml
- filename: anatomy-document-sets-api-openapi.yml
  format: yaml
  label: Anatomy Document Sets API
  slug: anatomy-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-document-sets-api-openapi.yml
- filename: anatomy-documents-api-openapi.yml
  format: yaml
  label: Anatomy Documents API
  slug: anatomy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-documents-api-openapi.yml
- filename: anatomy-patient-payments-api-openapi.yml
  format: yaml
  label: Anatomy Patient payments API
  slug: anatomy-patient-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-patient-payments-api-openapi.yml
- filename: anatomy-received-payments-api-openapi.yml
  format: yaml
  label: Anatomy Received payments API
  slug: anatomy-received-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-received-payments-api-openapi.yml
- filename: anatomy-remit-claims-api-openapi.yml
  format: yaml
  label: Anatomy Remit claims API
  slug: anatomy-remit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remit-claims-api-openapi.yml
- filename: anatomy-remits-api-openapi.yml
  format: yaml
  label: Anatomy Remits API
  slug: anatomy-remits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remits-api-openapi.yml
- filename: anatomy-tasks-api-openapi.yml
  format: yaml
  label: Anatomy Tasks API
  slug: anatomy-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-tasks-api-openapi.yml
- filename: anatomy-users-api-openapi.yml
  format: yaml
  label: Anatomy Users API
  slug: anatomy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-users-api-openapi.yml
- filename: anatomy-webhooks-api-openapi.yml
  format: yaml
  label: Anatomy Webhooks API
  slug: anatomy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: anatomy.com
  spf: true
hosts:
- cert_expires: Jan 16 09:50:33 2027 GMT
  host: www.anatomy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Anatomy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anatomy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Anatomy
provider_slug: anatomy
slug: anatomy-domain-security
source_filename: anatomy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anatomy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 09:50:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: anatomy.com\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anatomy/security/anatomy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Fintech
- Revenue Cycle Management
- Reconciliation
- Payments
- Medical Billing
---
