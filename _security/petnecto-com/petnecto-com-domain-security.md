---
api_specs:
- filename: petnecto-com-about-api-openapi.yml
  format: yaml
  label: Petnecto About API
  slug: petnecto-com-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-about-api-openapi.yml
- filename: petnecto-com-breeds-api-openapi.yml
  format: yaml
  label: Petnecto Breeds API
  slug: petnecto-com-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-breeds-api-openapi.yml
- filename: petnecto-com-filters-api-openapi.yml
  format: yaml
  label: Petnecto Filters API
  slug: petnecto-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-filters-api-openapi.yml
- filename: petnecto-com-freshness-api-openapi.yml
  format: yaml
  label: Petnecto Freshness API
  slug: petnecto-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-freshness-api-openapi.yml
- filename: petnecto-com-pets-api-openapi.yml
  format: yaml
  label: Petnecto Pets API
  slug: petnecto-com-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-pets-api-openapi.yml
- filename: petnecto-com-rescues-api-openapi.yml
  format: yaml
  label: Petnecto Rescues API
  slug: petnecto-com-rescues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-rescues-api-openapi.yml
- filename: petnecto-com-search-api-openapi.yml
  format: yaml
  label: Petnecto Search API
  slug: petnecto-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-search-api-openapi.yml
- filename: petnecto-com-shelters-api-openapi.yml
  format: yaml
  label: Petnecto Shelters API
  slug: petnecto-com-shelters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-shelters-api-openapi.yml
- filename: petnecto-com-sources-api-openapi.yml
  format: yaml
  label: Petnecto Sources API
  slug: petnecto-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-sources-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@squatch.cc"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: petnecto.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 14:16:56 2027 GMT
  host: petnecto.com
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
name: Petnecto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Petnecto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Petnecto
provider_slug: petnecto-com
slug: petnecto-com-domain-security
source_filename: petnecto-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: petnecto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:16:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: petnecto.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@squatch.cc\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petnecto-com/security/petnecto-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Pet Adoption
- Shelter Listings
- Open Data
- JSON:API
- AI Assistant
---
