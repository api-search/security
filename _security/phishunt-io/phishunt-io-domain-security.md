---
api_specs:
- filename: phishunt-io-analyze-api-openapi.yml
  format: yaml
  label: phishunt Analyze API
  slug: phishunt-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-analyze-api-openapi.yml
- filename: phishunt-io-brands-api-openapi.yml
  format: yaml
  label: phishunt Brands API
  slug: phishunt-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-brands-api-openapi.yml
- filename: phishunt-io-campaigns-api-openapi.yml
  format: yaml
  label: phishunt Campaigns API
  slug: phishunt-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-campaigns-api-openapi.yml
- filename: phishunt-io-certs-api-openapi.yml
  format: yaml
  label: phishunt Certs API
  slug: phishunt-io-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-certs-api-openapi.yml
- filename: phishunt-io-domains-api-openapi.yml
  format: yaml
  label: phishunt Domains API
  slug: phishunt-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-domains-api-openapi.yml
- filename: phishunt-io-enrich-api-openapi.yml
  format: yaml
  label: phishunt Enrich API
  slug: phishunt-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-enrich-api-openapi.yml
- filename: phishunt-io-feed-csv-api-openapi.yml
  format: yaml
  label: phishunt Feed.csv API
  slug: phishunt-io-feed-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-csv-api-openapi.yml
- filename: phishunt-io-feed-json-api-openapi.yml
  format: yaml
  label: phishunt Feed.json API
  slug: phishunt-io-feed-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-json-api-openapi.yml
- filename: phishunt-io-feed-txt-api-openapi.yml
  format: yaml
  label: phishunt Feed.txt API
  slug: phishunt-io-feed-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-feed-txt-api-openapi.yml
- filename: phishunt-io-search-json-api-openapi.yml
  format: yaml
  label: phishunt Search.json API
  slug: phishunt-io-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-search-json-api-openapi.yml
- filename: phishunt-io-stix-api-openapi.yml
  format: yaml
  label: phishunt Stix API
  slug: phishunt-io-stix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phishunt-io/openapi/phishunt-io-stix-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: phishunt.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 16:02:08 2027 GMT
  host: phishunt.io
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
name: phishunt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for phishunt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: phishunt
provider_slug: phishunt-io
slug: phishunt-io-domain-security
source_filename: phishunt-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phishunt.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:02:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: phishunt.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phishunt-io/security/phishunt-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- Threat Intelligence
- Phishing
- Open Source
- Real-Time
- Community
---
