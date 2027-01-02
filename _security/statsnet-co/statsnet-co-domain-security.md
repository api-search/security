---
api_specs:
- filename: statsnet-co-company-data-api-openapi.yml
  format: yaml
  label: Statsnet Company data API
  slug: statsnet-co-company-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-company-data-api-openapi.yml
- filename: statsnet-co-company-profile-api-openapi.yml
  format: yaml
  label: Statsnet Company profile API
  slug: statsnet-co-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-company-profile-api-openapi.yml
- filename: statsnet-co-contacts-api-openapi.yml
  format: yaml
  label: Statsnet Contacts API
  slug: statsnet-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-contacts-api-openapi.yml
- filename: statsnet-co-contracts-api-openapi.yml
  format: yaml
  label: Statsnet Contracts API
  slug: statsnet-co-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-contracts-api-openapi.yml
- filename: statsnet-co-export-api-openapi.yml
  format: yaml
  label: Statsnet Export API
  slug: statsnet-co-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-export-api-openapi.yml
- filename: statsnet-co-individuals-api-openapi.yml
  format: yaml
  label: Statsnet Individuals API
  slug: statsnet-co-individuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-individuals-api-openapi.yml
- filename: statsnet-co-reference-api-openapi.yml
  format: yaml
  label: Statsnet Reference API
  slug: statsnet-co-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-reference-api-openapi.yml
- filename: statsnet-co-relations-api-openapi.yml
  format: yaml
  label: Statsnet Relations API
  slug: statsnet-co-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-relations-api-openapi.yml
- filename: statsnet-co-search-api-openapi.yml
  format: yaml
  label: Statsnet Search API
  slug: statsnet-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-search-api-openapi.yml
- filename: statsnet-co-us-registry-api-openapi.yml
  format: yaml
  label: Statsnet US registry API
  slug: statsnet-co-us-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-us-registry-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: statsnet.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 12 01:33:46 2027 GMT
  host: statsnet.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statsnet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statsnet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Statsnet
provider_slug: statsnet-co
slug: statsnet-co-domain-security
source_filename: statsnet-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statsnet.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: statsnet.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statsnet-co/security/statsnet-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Business Verification
- Data
- Risk Assessment
---
