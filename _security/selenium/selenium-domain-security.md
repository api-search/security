---
api_specs:
- filename: selenium-cookies-api-openapi.yml
  format: yaml
  label: Selenium Cookies API
  slug: selenium-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-cookies-api-openapi.yml
- filename: selenium-elements-api-openapi.yml
  format: yaml
  label: Selenium Elements API
  slug: selenium-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-elements-api-openapi.yml
- filename: selenium-navigation-api-openapi.yml
  format: yaml
  label: Selenium Navigation API
  slug: selenium-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-navigation-api-openapi.yml
- filename: selenium-script-api-openapi.yml
  format: yaml
  label: Selenium Script API
  slug: selenium-script-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-script-api-openapi.yml
- filename: selenium-session-api-openapi.yml
  format: yaml
  label: Selenium Session API
  slug: selenium-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-session-api-openapi.yml
- filename: selenium-status-api-openapi.yml
  format: yaml
  label: Selenium Status API
  slug: selenium-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selenium/openapi/selenium-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: selenium.dev
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jan 19 01:40:22 2027 GMT
  host: www.selenium.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Selenium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Selenium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Selenium
provider_slug: selenium
slug: selenium-domain-security
source_filename: selenium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.selenium.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:40:22 2027 GMT\n  hsts: false\ndomains:\n- domain: selenium.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/selenium/security/selenium-domain-security.yml
summary_line: TLSv1.3
tags:
- Automation
- Browser
- End-to-End Testing
- Quality Assurance
- Testing
- WebDriver
---
