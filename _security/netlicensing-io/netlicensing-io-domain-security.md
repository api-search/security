---
api_specs:
- filename: netlicensing-io-bundle-api-openapi.yml
  format: yaml
  label: NetLicensing Bundle API
  slug: netlicensing-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-bundle-api-openapi.yml
- filename: netlicensing-io-license-api-openapi.yml
  format: yaml
  label: NetLicensing License API
  slug: netlicensing-io-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-license-api-openapi.yml
- filename: netlicensing-io-licensee-api-openapi.yml
  format: yaml
  label: NetLicensing Licensee API
  slug: netlicensing-io-licensee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensee-api-openapi.yml
- filename: netlicensing-io-licensetemplate-api-openapi.yml
  format: yaml
  label: NetLicensing License Template API
  slug: netlicensing-io-licensetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensetemplate-api-openapi.yml
- filename: netlicensing-io-licensingmodel-api-openapi.yml
  format: yaml
  label: NetLicensing Licensing Model API
  slug: netlicensing-io-licensingmodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-licensingmodel-api-openapi.yml
- filename: netlicensing-io-notification-api-openapi.yml
  format: yaml
  label: NetLicensing Notification API
  slug: netlicensing-io-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-notification-api-openapi.yml
- filename: netlicensing-io-product-api-openapi.yml
  format: yaml
  label: NetLicensing Product API
  slug: netlicensing-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-product-api-openapi.yml
- filename: netlicensing-io-productmodule-api-openapi.yml
  format: yaml
  label: NetLicensing Product Module API
  slug: netlicensing-io-productmodule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-productmodule-api-openapi.yml
- filename: netlicensing-io-reporting-api-openapi.yml
  format: yaml
  label: NetLicensing Reporting API
  slug: netlicensing-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-reporting-api-openapi.yml
- filename: netlicensing-io-token-api-openapi.yml
  format: yaml
  label: NetLicensing Token API
  slug: netlicensing-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-token-api-openapi.yml
- filename: netlicensing-io-transaction-api-openapi.yml
  format: yaml
  label: NetLicensing Transaction API
  slug: netlicensing-io-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-transaction-api-openapi.yml
- filename: netlicensing-io-utility-api-openapi.yml
  format: yaml
  label: NetLicensing Utility API
  slug: netlicensing-io-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-utility-api-openapi.yml
- filename: netlicensing-io-payment-method-api-openapi.yml
  format: yaml
  label: NetLicensing Payment Method API
  slug: netlicensing-io-payment-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netlicensing-io/openapi/netlicensing-io-payment-method-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "zerossl.com"
  - 0 iodef "mailto:info@netlicensing.io"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: netlicensing.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: netlicensing.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NetLicensing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NetLicensing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NetLicensing
provider_slug: netlicensing-io
slug: netlicensing-io-domain-security
source_filename: netlicensing-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netlicensing.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: netlicensing.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"zerossl.com\"\n  - 0 iodef \"mailto:info@netlicensing.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netlicensing-io/security/netlicensing-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Software Licensing
- Licensing as a Service
- Entitlements
- Subscription
- Monetization
- MCP
- Software-as-a-Service
---
