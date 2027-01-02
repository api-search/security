---
api_specs:
- filename: zippykid-account-api-openapi.yml
  format: yaml
  label: ZippyKid Account API
  slug: zippykid-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-account-api-openapi.yml
- filename: zippykid-activity-api-openapi.yml
  format: yaml
  label: ZippyKid Activity API
  slug: zippykid-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-activity-api-openapi.yml
- filename: zippykid-auth-api-openapi.yml
  format: yaml
  label: ZippyKid Auth API
  slug: zippykid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-auth-api-openapi.yml
- filename: zippykid-collaborators-api-openapi.yml
  format: yaml
  label: ZippyKid Collaborators API
  slug: zippykid-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-collaborators-api-openapi.yml
- filename: zippykid-http-api-openapi.yml
  format: yaml
  label: 'ZippyKid http: API'
  slug: zippykid-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-http-api-openapi.yml
- filename: zippykid-mu-plugins-api-openapi.yml
  format: yaml
  label: ZippyKid Mu Plugins API
  slug: zippykid-mu-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-mu-plugins-api-openapi.yml
- filename: zippykid-sites-api-openapi.yml
  format: yaml
  label: ZippyKid Sites API
  slug: zippykid-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-sites-api-openapi.yml
- filename: zippykid-zones-api-openapi.yml
  format: yaml
  label: ZippyKid Zones API
  slug: zippykid-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zippykid/openapi/zippykid-zones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pressable.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - twilio
hosts:
- cert_expires: Jan 24 00:42:38 2027 GMT
  host: pressable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 17:12:29 2027 GMT
  host: my.pressable.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ZippyKid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZippyKid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ZippyKid
provider_slug: zippykid
slug: zippykid-domain-security
source_filename: zippykid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pressable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 00:42:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: my.pressable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:12:29 2027 GMT\n  hsts: null\ndomains:\n- domain: pressable.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org;validationmethods=dns-01;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/36334489\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - twilio\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zippykid/security/zippykid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WordPress
- Managed Hosting
- WordPress Hosting
- Web Hosting
- WP Cloud
- MCP
- DevOps
---
