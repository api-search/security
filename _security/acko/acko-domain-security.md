---
api_specs:
- filename: acko-apis-api-openapi.yml
  format: yaml
  label: Acko APIs API
  slug: acko-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-apis-api-openapi.yml
- filename: acko-authentication-api-openapi.yml
  format: yaml
  label: Acko Authentication API
  slug: acko-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-authentication-api-openapi.yml
- filename: acko-create-claims-api-openapi.yml
  format: yaml
  label: Acko Create Claims API
  slug: acko-create-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-create-claims-api-openapi.yml
- filename: acko-credit-life-api-openapi.yml
  format: yaml
  label: Acko Credit Life API
  slug: acko-credit-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-api-openapi.yml
- filename: acko-credit-life-proposal-api-openapi.yml
  format: yaml
  label: Acko Credit Life Proposal API
  slug: acko-credit-life-proposal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-proposal-api-openapi.yml
- filename: acko-cyber-protection-api-openapi.yml
  format: yaml
  label: Acko Cyber Protection API
  slug: acko-cyber-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-cyber-protection-api-openapi.yml
- filename: acko-electronics-api-openapi.yml
  format: yaml
  label: Acko Electronics API
  slug: acko-electronics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-electronics-api-openapi.yml
- filename: acko-financial-api-openapi.yml
  format: yaml
  label: Acko Financial API
  slug: acko-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-financial-api-openapi.yml
- filename: acko-fire-api-openapi.yml
  format: yaml
  label: Acko Fire API
  slug: acko-fire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-fire-api-openapi.yml
- filename: acko-get-claims-api-openapi.yml
  format: yaml
  label: Acko Get Claims API
  slug: acko-get-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-get-claims-api-openapi.yml
- filename: acko-gig-api-openapi.yml
  format: yaml
  label: Acko GIG API
  slug: acko-gig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-gig-api-openapi.yml
- filename: acko-health-api-openapi.yml
  format: yaml
  label: Acko Health API
  slug: acko-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-health-api-openapi.yml
- filename: acko-house-api-openapi.yml
  format: yaml
  label: Acko House API
  slug: acko-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-house-api-openapi.yml
- filename: acko-loan-shield-api-openapi.yml
  format: yaml
  label: Acko Loan Shield API
  slug: acko-loan-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-loan-shield-api-openapi.yml
- filename: acko-non-financial-api-openapi.yml
  format: yaml
  label: Acko Non Financial API
  slug: acko-non-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-non-financial-api-openapi.yml
- filename: acko-policy-retrieval-api-openapi.yml
  format: yaml
  label: Acko Policy Retrieval API
  slug: acko-policy-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-policy-retrieval-api-openapi.yml
- filename: acko-trip-api-openapi.yml
  format: yaml
  label: Acko Trip API
  slug: acko-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-trip-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: true
  domain: acko.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: api-setu.in
  spf: false
hosts:
- cert_expires: Feb 11 15:04:42 2027 GMT
  host: www.acko.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: betadirectory.api-setu.in
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: apisetu.gov.in
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Acko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acko, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Acko
provider_slug: acko
slug: acko-domain-security
source_filename: acko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acko.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:04:42 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: betadirectory.api-setu.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: apisetu.gov.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: acko.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: api-setu.in\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acko/security/acko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Consumer
- Insurance
- Insurtech
- Financial Services
- Digital Insurance
- India
- Embedded Insurance
---
