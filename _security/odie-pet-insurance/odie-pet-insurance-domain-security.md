---
api_specs:
- filename: odie-pet-insurance-breed-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Breed API
  slug: odie-pet-insurance-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-breed-api-openapi.yml
- filename: odie-pet-insurance-cart-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Cart API
  slug: odie-pet-insurance-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-cart-api-openapi.yml
- filename: odie-pet-insurance-claim-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Claim API
  slug: odie-pet-insurance-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-claim-api-openapi.yml
- filename: odie-pet-insurance-document-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Document API
  slug: odie-pet-insurance-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-document-api-openapi.yml
- filename: odie-pet-insurance-pet-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Pet API
  slug: odie-pet-insurance-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-pet-api-openapi.yml
- filename: odie-pet-insurance-policy-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Policy API
  slug: odie-pet-insurance-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-policy-api-openapi.yml
- filename: odie-pet-insurance-quote-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Quote API
  slug: odie-pet-insurance-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-quote-api-openapi.yml
- filename: odie-pet-insurance-renewals-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Renewals API
  slug: odie-pet-insurance-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-renewals-api-openapi.yml
- filename: odie-pet-insurance-user-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance User API
  slug: odie-pet-insurance-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-user-api-openapi.yml
- filename: odie-pet-insurance-webhook-events-api-openapi.yml
  format: yaml
  label: Odie Pet Insurance Webhook Events API
  slug: odie-pet-insurance-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/odie-pet-insurance/openapi/odie-pet-insurance-webhook-events-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:bryant@odiepetinsurance.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getodie.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 17:04:46 2027 GMT
  host: getodie.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Odie Pet Insurance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Odie Pet Insurance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Odie Pet Insurance
provider_slug: odie-pet-insurance
slug: odie-pet-insurance-domain-security
source_filename: odie-pet-insurance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getodie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:04:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: getodie.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:bryant@odiepetinsurance.com\"\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/odie-pet-insurance/security/odie-pet-insurance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- Pets
- Health
- Wellness
- United States
---
