---
api_specs:
- filename: apache-servicemix-bundles-api-openapi.yml
  format: yaml
  label: Apache ServiceMix Bundles API
  slug: apache-servicemix-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-servicemix/openapi/apache-servicemix-bundles-api-openapi.yml
- filename: apache-servicemix-endpoints-api-openapi.yml
  format: yaml
  label: Apache ServiceMix Endpoints API
  slug: apache-servicemix-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-servicemix/openapi/apache-servicemix-endpoints-api-openapi.yml
- filename: apache-servicemix-messaging-api-openapi.yml
  format: yaml
  label: Apache ServiceMix Messaging API
  slug: apache-servicemix-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-servicemix/openapi/apache-servicemix-messaging-api-openapi.yml
- filename: apache-servicemix-routes-api-openapi.yml
  format: yaml
  label: Apache ServiceMix Routes API
  slug: apache-servicemix-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-servicemix/openapi/apache-servicemix-routes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 10 19:48:00 2027 GMT
  host: apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: servicemix.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache ServiceMix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache ServiceMix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache ServiceMix
provider_slug: apache-servicemix
slug: apache-servicemix-domain-security
source_filename: apache-servicemix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:48:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: servicemix.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n  \
  \  checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-servicemix/security/apache-servicemix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Enterprise Integration
- ESB
- Integration
- Messaging
- OSGi
- Apache
- Open Source
---
