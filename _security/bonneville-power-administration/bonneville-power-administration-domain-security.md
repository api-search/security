---
api_specs:
- filename: bonneville-power-administration-customers-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Customers API
  slug: bonneville-power-administration-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-customers-api-openapi.yml
- filename: bonneville-power-administration-hydrology-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Hydrology API
  slug: bonneville-power-administration-hydrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-hydrology-api-openapi.yml
- filename: bonneville-power-administration-right-of-way-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Right of Way API
  slug: bonneville-power-administration-right-of-way-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-right-of-way-api-openapi.yml
- filename: bonneville-power-administration-service-area-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Service Area API
  slug: bonneville-power-administration-service-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-service-area-api-openapi.yml
- filename: bonneville-power-administration-transmission-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Transmission API
  slug: bonneville-power-administration-transmission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-transmission-api-openapi.yml
- filename: bonneville-power-administration-catalog-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Catalog API
  slug: bonneville-power-administration-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-catalog-api-openapi.yml
- filename: bonneville-power-administration-collection-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Collection API
  slug: bonneville-power-administration-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-collection-api-openapi.yml
- filename: bonneville-power-administration-geoservice-beta-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Geoservice Beta API
  slug: bonneville-power-administration-geoservice-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-geoservice-beta-api-openapi.yml
- filename: bonneville-power-administration-ogcitem-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Ogc Item API
  slug: bonneville-power-administration-ogcitem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-ogcitem-api-openapi.yml
- filename: bonneville-power-administration-ogcitemaggregation-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Ogc Item Aggregation API
  slug: bonneville-power-administration-ogcitemaggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-ogcitemaggregation-api-openapi.yml
- filename: bonneville-power-administration-ogcroot-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Ogc Root API
  slug: bonneville-power-administration-ogcroot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-ogcroot-api-openapi.yml
- filename: bonneville-power-administration-ogcrootconformance-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Ogc Root Conformance API
  slug: bonneville-power-administration-ogcrootconformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-ogcrootconformance-api-openapi.yml
- filename: bonneville-power-administration-queryable-api-openapi.yml
  format: yaml
  label: Bonneville Power Administration Queryable API
  slug: bonneville-power-administration-queryable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bonneville-power-administration/openapi/bonneville-power-administration-queryable-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "entrust.net"
  - 0 iodef "mailto:dns-admin@bpa.gov"
  - 0 issue "ssl.com"
  - 0 issue "identrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bpa.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - webex
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: arcgis.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun  6 22:39:12 2027 GMT
  host: www.bpa.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: data-bpagis.hub.arcgis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: services3.arcgis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bonneville Power Administration Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bonneville Power Administration, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Bonneville Power Administration
provider_slug: bonneville-power-administration
slug: bonneville-power-administration-domain-security
source_filename: bonneville-power-administration-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bpa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 22:39:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data-bpagis.hub.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services3.arcgis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bpa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 iodef \"mailto:dns-admin@bpa.gov\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"identrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: arcgis.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bonneville-power-administration/security/bonneville-power-administration-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Energy
- Federal Government
- GIS
- Hydroelectric
- Pacific Northwest
- Power
- Transmission
- Wind
---
