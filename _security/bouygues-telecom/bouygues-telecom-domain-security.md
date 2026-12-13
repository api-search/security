---
api_specs:
- filename: bouygues-telecom-checkeligibilityforportability-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Eligibility For Portability API
  slug: bouygues-telecom-checkeligibilityforportability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkeligibilityforportability-api-openapi.yml
- filename: bouygues-telecom-checkemailaddress-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Email Address API
  slug: bouygues-telecom-checkemailaddress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkemailaddress-api-openapi.yml
- filename: bouygues-telecom-checkiban-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Check Iban API
  slug: bouygues-telecom-checkiban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-checkiban-api-openapi.yml
- filename: bouygues-telecom-createcustomeraccount-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Create Customer Account API
  slug: bouygues-telecom-createcustomeraccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-createcustomeraccount-api-openapi.yml
- filename: bouygues-telecom-customer-management-api-openapi.yml
  format: yaml
  label: Bouygues Telecom Customer Management API
  slug: bouygues-telecom-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bouygues-telecom/openapi/bouygues-telecom-customer-management-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: bouyguestelecom.fr
  spf: true
hosts:
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: www.bouyguestelecom.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: developer.bouyguestelecom.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: api.bouyguestelecom.fr
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bouygues Telecom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bouygues Telecom, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bouygues Telecom
provider_slug: bouygues-telecom
slug: bouygues-telecom-domain-security
source_filename: bouygues-telecom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bouyguestelecom.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bouyguestelecom.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bouyguestelecom.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bouyguestelecom.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bouygues-telecom/security/bouygues-telecom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- Mobile
- Internet Service Provider
- France
- Customer Management
---
