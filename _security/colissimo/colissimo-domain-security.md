---
api_specs:
- filename: colissimo-description-et-exemples-des-m-thodes-du-ws-sls-api-openapi.yml
  format: yaml
  label: Colissimo Description et exemples des méthodes du WS SLS API
  slug: colissimo-description-et-exemples-des-m-thodes-du-ws-sls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colissimo/openapi/colissimo-description-et-exemples-des-m-thodes-du-ws-sls-api-openapi.yml
- filename: colissimo-g-n-ration-de-bordereau-de-d-pot-api-openapi.yml
  format: yaml
  label: Colissimo Génération de bordereau de dépot API
  slug: colissimo-g-n-ration-de-bordereau-de-d-pot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colissimo/openapi/colissimo-g-n-ration-de-bordereau-de-d-pot-api-openapi.yml
- filename: colissimo-slsinternalservice-services-destin-s-aux-applications-internes-api-openapi.yml
  format: yaml
  label: 'Colissimo SlsInternalService : Services destinés aux applications internes API'
  slug: colissimo-slsinternalservice-services-destin-s-aux-applications-internes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colissimo/openapi/colissimo-slsinternalservice-services-destin-s-aux-applications-internes-api-openapi.yml
- filename: colissimo-slsservicews-documentation-api-openapi.yml
  format: yaml
  label: 'Colissimo SlsServiceWS : documentation API'
  slug: colissimo-slsservicews-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colissimo/openapi/colissimo-slsservicews-documentation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: colissimo.fr
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: laposte.fr
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: www.colissimo.fr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.applications.colissimo.entreprise.laposte.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: ws.colissimo.fr
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Colissimo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Colissimo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Colissimo
provider_slug: colissimo
slug: colissimo-domain-security
source_filename: colissimo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.colissimo.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\n- host: www.applications.colissimo.entreprise.laposte.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\n- host: ws.colissimo.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: colissimo.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: laposte.fr\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/colissimo/security/colissimo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Shipping
- Logistics
- Parcel
- Labels
- Pickup Points
- France
---
