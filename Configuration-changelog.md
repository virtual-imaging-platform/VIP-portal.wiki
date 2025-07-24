# VIP-Portal

## version 4.0

- removed `boutiques.upload.repository`
- removed `boutiques.upload.deleteFile`
- removed `boutiques.application.requirements`
- removed `boutiques.application.rootFolder`
- removed `boutiques.application.class`
- removed `moteur.rest.enabled`, now always on
- removed `moteurlite.enabled`, now always on
- removed `ssh.publickey`

## version 3.0

- removed `keycloak.realm.url`, `keycloak.client.id` and `keycloak.client.secret`
- new `vip-oidc.json` config file, see [[here|API authentication#vip-portal-configuration]] 
- new `sma.enabled`  (default true)
- new `moteur.rest.enabled` (default false)
- new `moteur.rest.password`  (mandatory if and only if moteur.rest.enabled is true)

# GASW

## version 4.1

- new `source.script`

# WorkflowsDb-Common

## version 2.0.0

- adding `moteur2.plugins.workflowsdb.connection.hbm2ddl` (default `validate`)
- adding `moteur2.plugins.workflowsdb.connection.show_sql` (default `false`)

# SMA

## version 1.0.0

- adding `mail.port` (default `25`)