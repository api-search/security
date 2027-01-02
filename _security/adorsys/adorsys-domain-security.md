---
api_specs:
- filename: adorsys-admin-api-controller-api-openapi.yml
  format: yaml
  label: adorsys Admin API Controller API
  slug: adorsys-admin-api-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-admin-api-controller-api-openapi.yml
- filename: adorsys-auth-state-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Auth State Consent Authorization API
  slug: adorsys-auth-state-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-auth-state-consent-authorization-api-openapi.yml
- filename: adorsys-from-aspsp-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys From ASPSP Consent Authorization API
  slug: adorsys-from-aspsp-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-from-aspsp-consent-authorization-api-openapi.yml
- filename: adorsys-psu-authentication-and-consent-approval-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication and consent approval API
  slug: adorsys-psu-authentication-and-consent-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-and-consent-approval-api-openapi.yml
- filename: adorsys-psu-authentication-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication API
  slug: adorsys-psu-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-api-openapi.yml
- filename: adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Account information service (AIS) API
  slug: adorsys-tpp-banking-api-account-information-service-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
- filename: adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Payment Status (PIS) API
  slug: adorsys-tpp-banking-api-payment-status-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
- filename: adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Single Payment (PIS) API
  slug: adorsys-tpp-banking-api-single-payment-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
- filename: adorsys-tppbanksearch-api-openapi.yml
  format: yaml
  label: adorsys Tpp Bank Search API
  slug: adorsys-tppbanksearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tppbanksearch-api-openapi.yml
- filename: adorsys-update-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Update Consent Authorization API
  slug: adorsys-update-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-update-consent-authorization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:admins@adorsys.de"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: adorsys.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  2 22:08:30 2027 GMT
  host: adorsys.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: adorsys Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for adorsys, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: adorsys
provider_slug: adorsys
slug: adorsys-domain-security
source_filename: adorsys-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adorsys.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:08:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: adorsys.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:admins@adorsys.de\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adorsys/security/adorsys-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Open Banking
- PSD2
- Open Source
- Identity
- Software Engineering
- Fintech
---
