---
api_specs:
- filename: also-com-authenticate-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Authenticate API
  slug: also-com-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-authenticate-api-openapi.yml
- filename: also-com-company-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Company API
  slug: also-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-company-api-openapi.yml
- filename: also-com-credit-check-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Credit check API
  slug: also-com-credit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-credit-check-api-openapi.yml
- filename: also-com-departments-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Departments API
  slug: also-com-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-departments-api-openapi.yml
- filename: also-com-marketplace-price-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace price management API
  slug: also-com-marketplace-price-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-price-management-api-openapi.yml
- filename: also-com-marketplace-services-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace services API
  slug: also-com-marketplace-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-services-api-openapi.yml
- filename: also-com-marketplaces-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplaces API
  slug: also-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplaces-api-openapi.yml
- filename: also-com-renew-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Renew API
  slug: also-com-renew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-renew-api-openapi.yml
- filename: also-com-reports-and-invoices-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reports and Invoices API
  slug: also-com-reports-and-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reports-and-invoices-api-openapi.yml
- filename: also-com-reseller-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reseller API
  slug: also-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reseller-api-openapi.yml
- filename: also-com-security-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Security API
  slug: also-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-security-api-openapi.yml
- filename: also-com-special-deal-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Special Deal API
  slug: also-com-special-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-special-deal-api-openapi.yml
- filename: also-com-subscription-actions-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription actions API
  slug: also-com-subscription-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-actions-api-openapi.yml
- filename: also-com-subscription-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription API
  slug: also-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-api-openapi.yml
- filename: also-com-subscription-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription management API
  slug: also-com-subscription-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-management-api-openapi.yml
- filename: also-com-terminate-account-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Terminate account API
  slug: also-com-terminate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-terminate-account-api-openapi.yml
- filename: also-com-upgrade-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Upgrade API
  slug: also-com-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-upgrade-api-openapi.yml
- filename: also-com-user-api-openapi.yml
  format: yaml
  label: ALSO Holding AG User API
  slug: also-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-user-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: also.com
  spf: true
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: also.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ALSO Holding AG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ALSO Holding AG, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ALSO Holding AG
provider_slug: also-com
slug: also-com-domain-security
source_filename: also-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: also.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: also.com\n  dnssec: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/also-com/security/also-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- IT Distribution
- Cloud Marketplace
- Technology Provider
- B2B
- Reseller
- IoT
- Cybersecurity
---
