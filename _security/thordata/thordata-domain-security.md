---
api_specs:
- filename: thordata-locations-api-openapi.yml
  format: yaml
  label: Thordata Locations API
  slug: thordata-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-locations-api-openapi.yml
- filename: thordata-proxy-extract-api-openapi.yml
  format: yaml
  label: Thordata Proxy IP Extract API
  slug: thordata-proxy-ip-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-proxy-extract-api-openapi.yml
- filename: thordata-account-api-openapi.yml
  format: yaml
  label: Thordata Account API
  slug: thordata-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-account-api-openapi.yml
- filename: thordata-proxy-api-openapi.yml
  format: yaml
  label: Thordata Proxy API
  slug: thordata-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-proxy-api-openapi.yml
- filename: thordata-proxy-users-api-openapi.yml
  format: yaml
  label: Thordata Proxy Users API
  slug: thordata-proxy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-proxy-users-api-openapi.yml
- filename: thordata-serp-api-api-openapi.yml
  format: yaml
  label: Thordata SERP API
  slug: thordata-serp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-serp-api-api-openapi.yml
- filename: thordata-tasks-api-openapi.yml
  format: yaml
  label: Thordata Tasks API
  slug: thordata-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-tasks-api-openapi.yml
- filename: thordata-web-scraper-api-api-openapi.yml
  format: yaml
  label: Thordata Web Scraper API
  slug: thordata-web-scraper-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-web-scraper-api-api-openapi.yml
- filename: thordata-whitelist-api-openapi.yml
  format: yaml
  label: Thordata Whitelist API
  slug: thordata-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-whitelist-api-openapi.yml
- filename: thordata-public-api-api-openapi.yml
  format: yaml
  label: Thordata Public API
  slug: thordata-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-public-api-api-openapi.yml
- filename: thordata-universal-api-api-openapi.yml
  format: yaml
  label: Thordata Universal API
  slug: thordata-universal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thordata/openapi/thordata-universal-api-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "certum.pl"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: thordata.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 28 04:45:07 2027 GMT
  host: www.thordata.com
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
  tls_version: TLSv1.2
- cert_expires: Jan 28 14:43:54 2027 GMT
  host: doc.thordata.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 28 04:45:07 2027 GMT
  host: openapi.thordata.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Thordata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thordata, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Thordata
provider_slug: thordata
slug: thordata-domain-security
source_filename: thordata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thordata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 28 04:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: doc.thordata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:43:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: openapi.thordata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 28 04:45:07 2027 GMT\n  hsts: null\ndomains:\n- domain: thordata.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\
  \n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"certum.pl\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thordata/security/thordata-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Proxy Network
- Web Scraping
- Data Extraction
- SERP
- Search data
- Web unblocking
- Residential Proxies
- Mobile Proxies
- ISP Proxies
- Datacenter Proxies
- Scraping Browser
- Data-for-AI
- RAG data pipelines
- Web Data
---
