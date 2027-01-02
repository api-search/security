---
api_specs:
- filename: frp-clients-api-openapi.yml
  format: yaml
  label: frp Clients API
  slug: frp-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-clients-api-openapi.yml
- filename: frp-configuration-api-openapi.yml
  format: yaml
  label: frp Configuration API
  slug: frp-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-configuration-api-openapi.yml
- filename: frp-health-api-openapi.yml
  format: yaml
  label: frp Health API
  slug: frp-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-health-api-openapi.yml
- filename: frp-lifecycle-api-openapi.yml
  format: yaml
  label: frp Lifecycle API
  slug: frp-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-lifecycle-api-openapi.yml
- filename: frp-metrics-api-openapi.yml
  format: yaml
  label: frp Metrics API
  slug: frp-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-metrics-api-openapi.yml
- filename: frp-proxies-api-openapi.yml
  format: yaml
  label: frp Proxies API
  slug: frp-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-proxies-api-openapi.yml
- filename: frp-server-api-openapi.yml
  format: yaml
  label: frp Server API
  slug: frp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-server-api-openapi.yml
- filename: frp-status-api-openapi.yml
  format: yaml
  label: frp Status API
  slug: frp-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-status-api-openapi.yml
- filename: frp-store-api-openapi.yml
  format: yaml
  label: frp Store API
  slug: frp-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frp/openapi/frp-store-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - gofrp.github.io.
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: gofrp.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 21:01:09 2027 GMT
  host: gofrp.org
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: frp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for frp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: frp
provider_slug: frp
slug: frp-domain-security
source_filename: frp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gofrp.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:01:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: gofrp.org\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - gofrp.github.io.\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frp/security/frp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- NAT Traversal
- Reverse Proxy
- Tunneling
- Open Source
---
