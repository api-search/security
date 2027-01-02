---
api_specs:
- filename: wappalyzer-metadata-api-openapi.yml
  format: yaml
  label: Wappalyzer Metadata API
  slug: wappalyzer-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-metadata-api-openapi.yml
- filename: wappalyzer-basics-api-openapi.yml
  format: yaml
  label: Wappalyzer Basics API
  slug: wappalyzer-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-basics-api-openapi.yml
- filename: wappalyzer-lists-api-openapi.yml
  format: yaml
  label: Wappalyzer Lists API
  slug: wappalyzer-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-lists-api-openapi.yml
- filename: wappalyzer-lookup-api-openapi.yml
  format: yaml
  label: Wappalyzer Lookup API
  slug: wappalyzer-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-lookup-api-openapi.yml
- filename: wappalyzer-subdomains-api-openapi.yml
  format: yaml
  label: Wappalyzer Subdomains API
  slug: wappalyzer-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-subdomains-api-openapi.yml
- filename: wappalyzer-verify-api-openapi.yml
  format: yaml
  label: Wappalyzer Verify API
  slug: wappalyzer-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wappalyzer/openapi/wappalyzer-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wappalyzer.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - stripe
hosts:
- cert_expires: Mar  7 18:31:59 2027 GMT
  host: www.wappalyzer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.wappalyzer.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 18:31:59 2027 GMT
  host: mcp.wappalyzer.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wappalyzer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wappalyzer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wappalyzer
provider_slug: wappalyzer
slug: wappalyzer-domain-security
source_filename: wappalyzer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wappalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:31:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.wappalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: false\n- host: mcp.wappalyzer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:31:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wappalyzer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wappalyzer/security/wappalyzer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Technology Detection
- Technographics
- Website Analysis
- CMS Detection
- Framework Detection
- Lead Enrichment
- Sales Intelligence
- Subdomain Discovery
- Email Verification
- Market Research
- Data Enrichment
---
