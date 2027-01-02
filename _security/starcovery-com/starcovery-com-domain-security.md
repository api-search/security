---
api_specs:
- filename: starcovery-com-billing-api-openapi.yml
  format: yaml
  label: Starcovery Billing API
  slug: starcovery-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-billing-api-openapi.yml
- filename: starcovery-com-campaigns-api-openapi.yml
  format: yaml
  label: Starcovery Campaigns API
  slug: starcovery-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-campaigns-api-openapi.yml
- filename: starcovery-com-contact-api-openapi.yml
  format: yaml
  label: Starcovery Contact API
  slug: starcovery-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-contact-api-openapi.yml
- filename: starcovery-com-feedback-api-openapi.yml
  format: yaml
  label: Starcovery Feedback API
  slug: starcovery-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-feedback-api-openapi.yml
- filename: starcovery-com-health-api-openapi.yml
  format: yaml
  label: Starcovery Health API
  slug: starcovery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-health-api-openapi.yml
- filename: starcovery-com-keys-api-openapi.yml
  format: yaml
  label: Starcovery Keys API
  slug: starcovery-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-keys-api-openapi.yml
- filename: starcovery-com-profileclaims-api-openapi.yml
  format: yaml
  label: Starcovery Profile Claims API
  slug: starcovery-com-profileclaims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-profileclaims-api-openapi.yml
- filename: starcovery-com-search-api-openapi.yml
  format: yaml
  label: Starcovery Search API
  slug: starcovery-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-search-api-openapi.yml
- filename: starcovery-com-threads-api-openapi.yml
  format: yaml
  label: Starcovery Threads API
  slug: starcovery-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-threads-api-openapi.yml
- filename: starcovery-com-tools-api-openapi.yml
  format: yaml
  label: Starcovery Tools API
  slug: starcovery-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-tools-api-openapi.yml
- filename: starcovery-com-videos-api-openapi.yml
  format: yaml
  label: Starcovery Videos API
  slug: starcovery-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-videos-api-openapi.yml
- filename: starcovery-com-whoami-api-openapi.yml
  format: yaml
  label: Starcovery Whoami API
  slug: starcovery-com-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starcovery-com/openapi/starcovery-com-whoami-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: starcovery.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 28 13:55:46 2027 GMT
  host: www.starcovery.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Starcovery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Starcovery, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Starcovery
provider_slug: starcovery-com
slug: starcovery-com-domain-security
source_filename: starcovery-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.starcovery.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:55:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: starcovery.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/starcovery-com/security/starcovery-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Marketing
- Influencer
- Creator Economy
- Social Media
- Software-as-a-Service
---
