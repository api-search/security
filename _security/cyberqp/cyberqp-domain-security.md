---
api_specs:
- filename: cyberqp-account-api-openapi.yml
  format: yaml
  label: CyberQP Account API
  slug: cyberqp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-account-api-openapi.yml
- filename: cyberqp-auth-api-openapi.yml
  format: yaml
  label: CyberQP Auth API
  slug: cyberqp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-auth-api-openapi.yml
- filename: cyberqp-customer-api-openapi.yml
  format: yaml
  label: CyberQP Customer API
  slug: cyberqp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-customer-api-openapi.yml
- filename: cyberqp-events-api-openapi.yml
  format: yaml
  label: CyberQP Events API
  slug: cyberqp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-events-api-openapi.yml
- filename: cyberqp-identityverification-api-openapi.yml
  format: yaml
  label: CyberQP Identity Verification API
  slug: cyberqp-identityverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-identityverification-api-openapi.yml
- filename: cyberqp-jit-api-openapi.yml
  format: yaml
  label: CyberQP Jit API
  slug: cyberqp-jit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-api-openapi.yml
- filename: cyberqp-jit-policies-api-openapi.yml
  format: yaml
  label: CyberQP Jit Policies API
  slug: cyberqp-jit-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-policies-api-openapi.yml
- filename: cyberqp-tenant-api-openapi.yml
  format: yaml
  label: CyberQP Tenant API
  slug: cyberqp-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-tenant-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: cyberqp.ai
  spf: true
- caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazontrust.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: cyberqp.com
  spf: true
hosts:
- cert_expires: Jan 20 18:16:45 2027 GMT
  host: www.cyberqp.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 03:50:16 2027 GMT
  host: ca.cyberqp.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CyberQP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CyberQP, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CyberQP
provider_slug: cyberqp
slug: cyberqp-domain-security
source_filename: cyberqp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cyberqp.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:16:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ca.cyberqp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:50:16 2027 GMT\n  hsts: null\ndomains:\n- domain: cyberqp.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cyberqp.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cyberqp/security/cyberqp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cybersecurity
- Privileged Access Management
- Identity And Access Management
- Managed Service Providers
- Just-In-Time Access
- Password Management
---
