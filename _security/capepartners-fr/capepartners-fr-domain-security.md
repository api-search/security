---
api_specs:
- filename: capepartners-fr-activity-api-openapi.yml
  format: yaml
  label: Cape Partners Activity API
  slug: capepartners-fr-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-activity-api-openapi.yml
- filename: capepartners-fr-confidentiality-api-openapi.yml
  format: yaml
  label: Cape Partners Confidentiality API
  slug: capepartners-fr-confidentiality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-confidentiality-api-openapi.yml
- filename: capepartners-fr-dataquality-api-openapi.yml
  format: yaml
  label: Cape Partners Data Quality API
  slug: capepartners-fr-dataquality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-dataquality-api-openapi.yml
- filename: capepartners-fr-dealflow-api-openapi.yml
  format: yaml
  label: Cape Partners Deal Flow API
  slug: capepartners-fr-dealflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-dealflow-api-openapi.yml
- filename: capepartners-fr-discovery-api-openapi.yml
  format: yaml
  label: Cape Partners Discovery API
  slug: capepartners-fr-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-discovery-api-openapi.yml
- filename: capepartners-fr-exchange-api-openapi.yml
  format: yaml
  label: Cape Partners Exchange API
  slug: capepartners-fr-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-exchange-api-openapi.yml
- filename: capepartners-fr-identity-api-openapi.yml
  format: yaml
  label: Cape Partners Identity API
  slug: capepartners-fr-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-identity-api-openapi.yml
- filename: capepartners-fr-infomemos-api-openapi.yml
  format: yaml
  label: Cape Partners Info Memos API
  slug: capepartners-fr-infomemos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-infomemos-api-openapi.yml
- filename: capepartners-fr-interest-api-openapi.yml
  format: yaml
  label: Cape Partners Interest API
  slug: capepartners-fr-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-interest-api-openapi.yml
- filename: capepartners-fr-mandate-api-openapi.yml
  format: yaml
  label: Cape Partners Mandate API
  slug: capepartners-fr-mandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-mandate-api-openapi.yml
- filename: capepartners-fr-matching-api-openapi.yml
  format: yaml
  label: Cape Partners Matching API
  slug: capepartners-fr-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-matching-api-openapi.yml
- filename: capepartners-fr-pairings-api-openapi.yml
  format: yaml
  label: Cape Partners Pairings API
  slug: capepartners-fr-pairings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-pairings-api-openapi.yml
- filename: capepartners-fr-registration-api-openapi.yml
  format: yaml
  label: Cape Partners Registration API
  slug: capepartners-fr-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-registration-api-openapi.yml
- filename: capepartners-fr-search-api-openapi.yml
  format: yaml
  label: Cape Partners Search API
  slug: capepartners-fr-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-search-api-openapi.yml
- filename: capepartners-fr-valuation-api-openapi.yml
  format: yaml
  label: Cape Partners Valuation API
  slug: capepartners-fr-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-valuation-api-openapi.yml
- filename: capepartners-fr-documents-api-openapi.yml
  format: yaml
  label: Cape Partners Documents API
  slug: capepartners-fr-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-documents-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: capepartners.fr
  spf: true
hosts:
- cert_expires: Mar  5 13:37:33 2027 GMT
  host: www.capepartners.fr
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- host: sniffer.capepartners.fr
  https: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cape Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cape Partners, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cape Partners
provider_slug: capepartners-fr
slug: capepartners-fr-domain-security
source_filename: capepartners-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capepartners.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:37:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: sniffer.capepartners.fr\n  https: false\ndomains:\n- domain: capepartners.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capepartners-fr/security/capepartners-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mergers and Acquisitions
- Deal Flow
- Valuation
- Investment
- Financial Services
- Agents
- A2A
- France
- Technology
- Software-as-a-Service
---
