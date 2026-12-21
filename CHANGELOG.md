# Changelog

<!--
Use the following schema when setting up the Changelog for a new release. Remove empty sections before publishing.

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security
-->

## [0.33.0] - 2026-12-21

apso-io now declares apso-aws and apso-gcp as optional dependencies, so it no longer pulls in either cloud SDK transitively. When updating, add the dependency for each backend you use if your build doesn't already declare it:

- For S3 (`S3FileDescriptor` or `s3://` URIs), add `"com.kevel" %% "apso-aws" % "0.33.0"`.
- For Google Cloud Storage (`GCSFileDescriptor` or `gs://` URIs), add `"com.kevel" %% "apso-gcp" % "0.33.0"`.

Local files and SFTP still work with `apso-io` alone.

### Changed

- Update sbt to 2.1.3 ([#1299](https://github.com/adzerk/apso/pull/1299)).
- Update s3, s3-transfer-manager to 2.61.0 ([#1300](https://github.com/adzerk/apso/pull/1300)).
- Make AWS and GCP dependencies optional in apso-io ([#1301](https://github.com/adzerk/apso/pull/1301)).
- Update google-cloud-storage to 2.82.0 ([#1302](https://github.com/adzerk/apso/pull/1302)).
- Update s3, s3-transfer-manager to 2.61.4 ([#1303](https://github.com/adzerk/apso/pull/1303)).
- Update unirest-java-core to 4.13.3 ([#1304](https://github.com/adzerk/apso/pull/1304)).
- Update sbt to 2.1.4 ([#1305](https://github.com/adzerk/apso/pull/1305)).

[0.33.0]: https://github.com/adzerk/apso/compare/v0.32.0...v0.33.0

## [0.32.0] - 2026-12-14

In this release, Scala Logging has been updated to 4.0.0. Downstream consumers using Scala Logging 3.x must upgrade to 4.x when adopting Apso 0.32.0.

### Changed

- Update unirest-java-core to 4.12.15 ([#1292](https://github.com/adzerk/apso/pull/1292)).
- Update s3, s3-transfer-manager to 2.60.4 ([#1293](https://github.com/adzerk/apso/pull/1293)).
- Update google-cloud-storage to 2.81.0 ([#1294](https://github.com/adzerk/apso/pull/1294)).
- Update unirest-java-core to 4.13.1 ([#1295](https://github.com/adzerk/apso/pull/1295)).
- Update scala-logging to 4.0.0 ([#1296](https://github.com/adzerk/apso/pull/1296)).
- Update joda-time to 2.15.2 ([#1297](https://github.com/adzerk/apso/pull/1297)).

[0.32.0]: https://github.com/adzerk/apso/compare/v0.31.0...v0.32.0

## [0.31.0] - 2026-12-10

This release contains one breaking change: it updates sshj to 0.50.0, a security release with stricter defaults.

This only affects `SftpFileDescriptor` in `apso-io`, which now connects using modern SSH algorithms only. Connections to up-to-date SFTP servers, such as a current OpenSSH, keep working. Connections to older servers that only support legacy algorithms now fail, and DSA private keys no longer work. The legacy algorithms are SHA-1 RSA signatures (`ssh-rsa`), DSA, SHA-1 key exchanges, CBC ciphers and HMAC-SHA1. `apso-io` has no option to turn them back on. If you depend on sshj directly, read the [sshj 0.50.0 upgrade notes](https://github.com/hierynomus/sshj/releases/tag/v0.50.0).

### Changed

- Update google-cloud-storage to 2.80.0 ([#1283](https://github.com/adzerk/apso/pull/1283)).
- Update aws-crt to 0.50.3 ([#1287](https://github.com/adzerk/apso/pull/1287)).
- Update sshj to 0.50.0 (breaking) ([#1288](https://github.com/adzerk/apso/pull/1288)).
- Update unirest-java-core to 4.12.14 ([#1289](https://github.com/adzerk/apso/pull/1289)).
- Update s3, s3-transfer-manager to 2.60.2 ([#1290](https://github.com/adzerk/apso/pull/1290)).

[0.31.0]: https://github.com/adzerk/apso/compare/v0.30.0...v0.31.0

## [0.30.0] - 2026-12-03

This release contains two breaking changes. It updates Pekko and Pekko HTTP to 2.0, and it removes BouncyCastle from `apso-encryption`.

Pekko is a provided dependency, so users of `apso-pekko` and `apso-pekko-http` must also be on Pekko 2.x and Pekko HTTP 2.x. `apso-encryption` now uses the JDK's built-in crypto provider. It no longer registers `BouncyCastleProvider` globally or brings BouncyCastle in transitively.

### Changed

- Update joda-time to 2.15.1 ([#1237](https://github.com/adzerk/apso/pull/1237)).
- Update specs2 to version 5 ([#1240](https://github.com/adzerk/apso/pull/1240)).
- Update typesafe:config to 1.4.10 ([#1248](https://github.com/adzerk/apso/pull/1248)).
- Update sbt-release to 1.6.0 ([#1259](https://github.com/adzerk/apso/pull/1259)).
- Update sbt-pgp to 2.4.0 ([#1262](https://github.com/adzerk/apso/pull/1262)).
- Update google-cloud-storage to 2.79.0 ([#1263](https://github.com/adzerk/apso/pull/1263)).
- Update mdoc, sbt-mdoc to 2.9.3 ([#1271](https://github.com/adzerk/apso/pull/1271)).
- Update aws-crt to 0.50.2 ([#1273](https://github.com/adzerk/apso/pull/1273)).
- Update unirest-java-core to 4.12.9 ([#1276](https://github.com/adzerk/apso/pull/1276)).
- Update sbt to 2.1.2 ([#1277](https://github.com/adzerk/apso/pull/1277)).
- Update s3, s3-transfer-manager to 2.59.14 ([#1278](https://github.com/adzerk/apso/pull/1278)).
- Update pekko-actor, ... to 2.0.0 and pekko-http, pekko-http-core, ... to 2.0.1 (breaking) ([#1279](https://github.com/adzerk/apso/pull/1279)).

### Removed

- Remove BouncyCastle from `apso-encryption`, including `BouncyCastleInitializer` and `EncryptionUtils.provider` (breaking) ([#1251](https://github.com/adzerk/apso/pull/1251)).

[0.30.0]: https://github.com/adzerk/apso/compare/v0.29.0...v0.30.0

## [0.29.0] - 2026-10-23

This release drops Scala 2 support, adds preloading and conditional rewrites to nullary caches and makes `GCSBucket` uploads retry on failure, matching the S3 implementation.

### Added

- Add preload mechanism for nullary caches ([#1197](https://github.com/adzerk/apso/pull/1197)).
- Allow skipping nullary cache rewrites with a predicate ([#1200](https://github.com/adzerk/apso/pull/1200)).

### Changed

- Test against JVM 25 ([#1201](https://github.com/adzerk/apso/pull/1201)).
- Update google-cloud-storage to 2.75.0 ([#1203](https://github.com/adzerk/apso/pull/1203)).
- Update joda-time to 2.15.0 ([#1204](https://github.com/adzerk/apso/pull/1204)).
- Update pekko-actor, ... to 1.7.1 ([#1206](https://github.com/adzerk/apso/pull/1206)).
- Update circe-core, circe-generic, ... to 0.14.17 ([#1210](https://github.com/adzerk/apso/pull/1210)).
- Update sshj to 0.41.2 ([#1213](https://github.com/adzerk/apso/pull/1213)).
- Update commons-codec to 1.23.0 ([#1214](https://github.com/adzerk/apso/pull/1214)).
- Update pekko-http, pekko-http-core, ... to 1.4.2 ([#1215](https://github.com/adzerk/apso/pull/1215)).
- Update unirest-java-core to 4.10.2 ([#1218](https://github.com/adzerk/apso/pull/1218)).
- Update sbt to 2.0.11 ([#1220](https://github.com/adzerk/apso/pull/1220)).
- Update aws-crt to 0.49.0 ([#1221](https://github.com/adzerk/apso/pull/1221)).
- Update scala3-compiler, tasty-core to 3.9.0 ([#1223](https://github.com/adzerk/apso/pull/1223)).
- Update specs2-core, specs2-junit, ... to 5.9.1 ([#1224](https://github.com/adzerk/apso/pull/1224)).
- Update s3, s3-transfer-manager to 2.57.2 ([#1226](https://github.com/adzerk/apso/pull/1226)).
- Enable retries for `GCSBucket` push ([#1228](https://github.com/adzerk/apso/pull/1228)).

### Removed

- Drop Scala 2 support ([#1222](https://github.com/adzerk/apso/pull/1222)).

[0.29.0]: https://github.com/adzerk/apso/compare/v0.28.0...v0.29.0

## [0.28.0] - 2026-09-30

This release bumps the minimum required Java version to 17, adds new caching capabilities and makes the implementation of `FileDescriptor`'s `move` more resilient.

### Added

- Add default for `cachedAsync` and a synchronous viewer over an async cache ([#1195](https://github.com/adzerk/apso/pull/1195)).

### Changed

- Bump Java version to 17 ([#1121](https://github.com/adzerk/apso/pull/1121)).
- Update mdoc, sbt-mdoc to 2.9.2 ([#1178](https://github.com/adzerk/apso/pull/1178)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.86 ([#1184](https://github.com/adzerk/apso/pull/1184)).
- Update sshj to 0.41.1 ([#1186](https://github.com/adzerk/apso/pull/1186)).
- Update joda-time to 2.14.4 ([#1187](https://github.com/adzerk/apso/pull/1187)).
- Update sbt to 2.0.9 ([#1188](https://github.com/adzerk/apso/pull/1188)).
- Update google-cloud-storage to 2.74.0 ([#1190](https://github.com/adzerk/apso/pull/1190)).
- Update s3, s3-transfer-manager to 2.55.6 ([#1192](https://github.com/adzerk/apso/pull/1192)).
- Expose Scaffeine `refreshAfterWrite` ([#1193](https://github.com/adzerk/apso/pull/1193)).

### Fixed

- Prefer CopyRequest for `move` API ([#1182](https://github.com/adzerk/apso/pull/1182)).

[0.28.0]: https://github.com/adzerk/apso/compare/v0.27.6...v0.28.0

## [0.27.6] - 2026-09-04

This release changes the `FileDescriptor` GCP and S3 implementations to retry using exponential backoff and `S3FileDescriptor` to retry on slow down errors (configurable through `aws.s3.retry.on-slow-down`).

### Changed

- Handle throttling in `FileDescriptor` implementations ([#1149](https://github.com/adzerk/apso/pull/1149)).
- Ensure publish process works in CI ([#1168](https://github.com/adzerk/apso/pull/1168)).
- Update google-cloud-storage to 2.72.0 ([#1169](https://github.com/adzerk/apso/pull/1169)).
- Update s3, s3-transfer-manager to 2.54.3 ([#1170](https://github.com/adzerk/apso/pull/1170)).
- Update s3, s3-transfer-manager to 2.54.5 ([#1171](https://github.com/adzerk/apso/pull/1171)).
- Update sbt to 2.0.8 ([#1172](https://github.com/adzerk/apso/pull/1172)).
- Update scalacheck to 1.20.0 ([#1173](https://github.com/adzerk/apso/pull/1173)).
- Update s3, s3-transfer-manager to 2.54.7 ([#1174](https://github.com/adzerk/apso/pull/1174)).
- Update s3, s3-transfer-manager to 2.54.10 ([#1175](https://github.com/adzerk/apso/pull/1175)).

### Fixed

- Work around duplicate sbt-boilerplate generation under sbt2 and bump version ([#1167](https://github.com/adzerk/apso/pull/1167)).

[0.27.6]: https://github.com/adzerk/apso/compare/v0.27.5...v0.27.6

## [0.27.5] - 2026-08-24

This release adds an experimental `move` method to `FileDescriptor` and makes it possible to invalidate the underlying
cache, either entirely or scoped to a key, for cached functions in `apso-caching`.

Note that the current implementation of `move` may not be resilient in all scenarios, specially when used in remote
file descriptors. We are planning to overhaul the `FileDescriptor` interfaces and implementations in upcoming releases.

### Added
- Add move operation to `FileDescriptor` and refine base typing ([#1128](https://github.com/adzerk/apso/pull/1128)).
- Add invalidation methods to cached functions ([#1160](https://github.com/adzerk/apso/pull/1160)).

### Changed
- Update typesafe:config to 1.4.9 ([#1084](https://github.com/adzerk/apso/pull/1084)).
- Update scala3-library to 3.3.8 ([#1089](https://github.com/adzerk/apso/pull/1089)).
- Update sbt, scripted-plugin to 1.12.13 ([#1098](https://github.com/adzerk/apso/pull/1098)).
- Update circe-core, circe-generic, ... to 0.14.16 ([#1100](https://github.com/adzerk/apso/pull/1100)).
- Update deprecated GitHub Actions ([#1108](https://github.com/adzerk/apso/pull/1108)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.85 ([#1112](https://github.com/adzerk/apso/pull/1112)).
- Make SyncEvidence a public class ([#1118](https://github.com/adzerk/apso/pull/1118)).
- Use uri instead of deprecated url in build.sbt ([#1119](https://github.com/adzerk/apso/pull/1119)).
- Tighten `scalafmt` settings ([#1120](https://github.com/adzerk/apso/pull/1120)).
- Update mdoc, sbt-mdoc to 2.9.1 ([#1123](https://github.com/adzerk/apso/pull/1123)).
- Update sbt-scalafmt to 2.6.2 ([#1124](https://github.com/adzerk/apso/pull/1124)).
- Add move operation to `FileDescriptor` and refine base typing ([#1128](https://github.com/adzerk/apso/pull/1128)).
- Remove unnecessary `FileDescriptor` overrides ([#1129](https://github.com/adzerk/apso/pull/1129)).
- Use global common settings in build.sbt ([#1133](https://github.com/adzerk/apso/pull/1133)).
- Update unirest-java-core to 4.10.1 ([#1134](https://github.com/adzerk/apso/pull/1134)).
- Update pekko-http, pekko-http-core, ... to 1.4.0 ([#1136](https://github.com/adzerk/apso/pull/1136)).
- Update joda-time to 2.14.3 ([#1138](https://github.com/adzerk/apso/pull/1138)).
- Update scalafmt-core to 3.11.5 ([#1140](https://github.com/adzerk/apso/pull/1140)).
- Format build files ([#1143](https://github.com/adzerk/apso/pull/1143)).
- Update commons-codec to 1.22.1 ([#1144](https://github.com/adzerk/apso/pull/1144)).
- Update google-cloud-storage to 2.71.0 ([#1146](https://github.com/adzerk/apso/pull/1146)).
- Update aws-crt to 0.48.4 ([#1158](https://github.com/adzerk/apso/pull/1158)).
- Add invalidation methods to cached functions ([#1160](https://github.com/adzerk/apso/pull/1160)).
- Update sbt-pgp to 2.3.2 ([#1161](https://github.com/adzerk/apso/pull/1161)).
- Update pekko-actor, ... to 1.7.0 ([#1162](https://github.com/adzerk/apso/pull/1162)).
- Update sbt to 2.0.7 ([#1163](https://github.com/adzerk/apso/pull/1163)).
- Update s3, s3-transfer-manager to 2.54.2 ([#1165](https://github.com/adzerk/apso/pull/1165)).

[0.27.5]: https://github.com/adzerk/apso/compare/v0.27.4...v0.27.5

## [0.27.4] - 2026-05-22

This release adds support for instantiating an `SftpFileDescriptor` with the private key content provided directly,
instead of from a file path.

### Added
- Add support for configuring private key content for SftpFileDescriptor ([#1075](https://github.com/adzerk/apso/pull/1075)).

### Changed
- Remove mention of the need for Java 11 ([#1017](https://github.com/adzerk/apso/pull/1017)).
- Update google-cloud-storage to 2.64.1 ([#1018](https://github.com/adzerk/apso/pull/1018)).
- Update sbt, scripted-plugin to 1.12.8 ([#1019](https://github.com/adzerk/apso/pull/1019)).
- Update s3, s3-transfer-manager to 2.42.21 ([#1020](https://github.com/adzerk/apso/pull/1020)).
- Update s3, s3-transfer-manager to 2.42.23 ([#1021](https://github.com/adzerk/apso/pull/1021)).
- Update aws-crt to 0.44.0 ([#1022](https://github.com/adzerk/apso/pull/1022)).
- Update unirest-java-core to 4.8.1 ([#1023](https://github.com/adzerk/apso/pull/1023)).
- Update s3, s3-transfer-manager to 2.42.25 ([#1024](https://github.com/adzerk/apso/pull/1024)).
- Update pekko-actor, ... to 1.5.0 ([#1025](https://github.com/adzerk/apso/pull/1025)).
- Update s3, s3-transfer-manager to 2.42.27 ([#1026](https://github.com/adzerk/apso/pull/1026)).
- Update s3, s3-transfer-manager to 2.42.28 ([#1027](https://github.com/adzerk/apso/pull/1027)).
- Update sbt, scripted-plugin to 1.12.9 ([#1028](https://github.com/adzerk/apso/pull/1028)).
- Update s3, s3-transfer-manager to 2.42.29 ([#1029](https://github.com/adzerk/apso/pull/1029)).
- Update s3, s3-transfer-manager to 2.42.33 ([#1031](https://github.com/adzerk/apso/pull/1031)).
- Update google-cloud-storage to 2.66.0 ([#1033](https://github.com/adzerk/apso/pull/1033)).
- Update mdoc, sbt-mdoc to 2.9.0 ([#1034](https://github.com/adzerk/apso/pull/1034)).
- Update sbt-scalafmt to 2.6.0 ([#1035](https://github.com/adzerk/apso/pull/1035)).
- Update scalafmt-core to 3.11.0 ([#1036](https://github.com/adzerk/apso/pull/1036)).
- Update google-cloud-storage to 2.67.0 ([#1037](https://github.com/adzerk/apso/pull/1037)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.84 ([#1038](https://github.com/adzerk/apso/pull/1038)).
- Update s3, s3-transfer-manager to 2.42.34 ([#1039](https://github.com/adzerk/apso/pull/1039)).
- Update aws-crt to 0.45.0 ([#1040](https://github.com/adzerk/apso/pull/1040)).
- Update s3, s3-transfer-manager to 2.42.35 ([#1041](https://github.com/adzerk/apso/pull/1041)).
- Update aws-crt to 0.45.1 ([#1042](https://github.com/adzerk/apso/pull/1042)).
- Update s3, s3-transfer-manager to 2.42.36 ([#1043](https://github.com/adzerk/apso/pull/1043)).
- Update s3, s3-transfer-manager to 2.42.37 ([#1044](https://github.com/adzerk/apso/pull/1044)).
- Update s3, s3-transfer-manager to 2.42.39 ([#1045](https://github.com/adzerk/apso/pull/1045)).
- Update commons-codec to 1.22.0 ([#1046](https://github.com/adzerk/apso/pull/1046)).
- Update s3, s3-transfer-manager to 2.42.41 ([#1047](https://github.com/adzerk/apso/pull/1047)).
- Update sbt, scripted-plugin to 1.12.10 ([#1048](https://github.com/adzerk/apso/pull/1048)).
- Update typesafe:config to 1.4.7 ([#1049](https://github.com/adzerk/apso/pull/1049)).
- Update joda-time to 2.14.2 ([#1050](https://github.com/adzerk/apso/pull/1050)).
- Update s3, s3-transfer-manager to 2.43.0 ([#1051](https://github.com/adzerk/apso/pull/1051)).
- Update aws-crt to 0.45.2 ([#1052](https://github.com/adzerk/apso/pull/1052)).
- Update pekko-actor, ... to 1.6.0 ([#1053](https://github.com/adzerk/apso/pull/1053)).
- Update s3, s3-transfer-manager to 2.43.2 ([#1054](https://github.com/adzerk/apso/pull/1054)).
- Update sbt, scripted-plugin to 1.12.11 ([#1055](https://github.com/adzerk/apso/pull/1055)).
- Update s3, s3-transfer-manager to 2.44.0 ([#1056](https://github.com/adzerk/apso/pull/1056)).
- Update unirest-java-core to 4.9.0 ([#1057](https://github.com/adzerk/apso/pull/1057)).
- Update typesafe:config to 1.4.8 ([#1058](https://github.com/adzerk/apso/pull/1058)).
- Update s3, s3-transfer-manager to 2.44.1 ([#1059](https://github.com/adzerk/apso/pull/1059)).
- Update s3, s3-transfer-manager to 2.44.2 ([#1060](https://github.com/adzerk/apso/pull/1060)).
- Update google-cloud-storage to 2.68.0 ([#1061](https://github.com/adzerk/apso/pull/1061)).
- Update s3, s3-transfer-manager to 2.44.3 ([#1062](https://github.com/adzerk/apso/pull/1062)).
- Update sbt-release to 1.5.0 ([#1063](https://github.com/adzerk/apso/pull/1063)).
- Update s3, s3-transfer-manager to 2.44.4 ([#1064](https://github.com/adzerk/apso/pull/1064)).
- Update aws-crt to 0.45.3 ([#1065](https://github.com/adzerk/apso/pull/1065)).
- Update unirest-java-core to 4.10.0 ([#1066](https://github.com/adzerk/apso/pull/1066)).
- Update sbt-scalafmt to 2.6.1 ([#1067](https://github.com/adzerk/apso/pull/1067)).
- Update scalafmt-core to 3.11.1 ([#1068](https://github.com/adzerk/apso/pull/1068)).
- Update aws-crt to 0.45.4 ([#1069](https://github.com/adzerk/apso/pull/1069)).
- Update s3, s3-transfer-manager to 2.44.6 ([#1070](https://github.com/adzerk/apso/pull/1070)).
- Update s3, s3-transfer-manager to 2.44.7 ([#1071](https://github.com/adzerk/apso/pull/1071)).
- Update s3, s3-transfer-manager to 2.44.8 ([#1072](https://github.com/adzerk/apso/pull/1072)).
- Update s3, s3-transfer-manager to 2.44.9 ([#1073](https://github.com/adzerk/apso/pull/1073)).
- Update s3, s3-transfer-manager to 2.44.10 ([#1074](https://github.com/adzerk/apso/pull/1074)).

[0.27.4]: https://github.com/adzerk/apso/compare/v0.27.3...v0.27.4

## [0.27.3] - 2026-03-25

This patch fixes an issue where `GCSBucket` would automatically transcode gzip-encoded content on upload and download,
breaking the `FileDescriptor` contract as implemented by `GCSFileDescriptor`, which delegates to `GCSBucket` underneath.

### Changed
- Update s3, s3-transfer-manager to 2.42.9 ([#1003](https://github.com/adzerk/apso/pull/1003)).
- Update s3, s3-transfer-manager to 2.42.11 ([#1004](https://github.com/adzerk/apso/pull/1004)).
- Update aws-crt to 0.43.8 ([#1005](https://github.com/adzerk/apso/pull/1005)).
- Update s3, s3-transfer-manager to 2.42.13 ([#1006](https://github.com/adzerk/apso/pull/1006)).
- Update sbt, scripted-plugin to 1.12.6 ([#1007](https://github.com/adzerk/apso/pull/1007)).
- Update s3, s3-transfer-manager to 2.42.15 ([#1008](https://github.com/adzerk/apso/pull/1008)).
- Update unirest-java-core to 4.8.0 ([#1009](https://github.com/adzerk/apso/pull/1009)).
- Update s3, s3-transfer-manager to 2.42.17 ([#1010](https://github.com/adzerk/apso/pull/1010)).
- Update s3, s3-transfer-manager to 2.42.18 ([#1012](https://github.com/adzerk/apso/pull/1012)).
- Update aws-crt to 0.43.9 ([#1013](https://github.com/adzerk/apso/pull/1013)).
- Update sbt, scripted-plugin to 1.12.7 ([#1014](https://github.com/adzerk/apso/pull/1014)).
- Update s3, s3-transfer-manager to 2.42.19 ([#1015](https://github.com/adzerk/apso/pull/1015)).

### Fixed
- Disable automatic gzip transcoding in `GCSBucket` on upload and download ([#1011](https://github.com/adzerk/apso/pull/1011)).

[0.27.3]: https://github.com/adzerk/apso/compare/v0.27.2...v0.27.3

## [0.27.2] - 2026-03-09

This patch fixes an issue where `SftpFileDescriptor.stream` would stop working indefinitely after a certain number of
failed retries due to incorrect client pool management upon failure.

### Changed
- Update unirest-java-core to 4.7.4 ([#956](https://github.com/adzerk/apso/pull/956)).
- Update sbt, scripted-plugin to 1.12.1 ([#957](https://github.com/adzerk/apso/pull/957)).
- Update s3, s3-transfer-manager to 2.41.15 ([#958](https://github.com/adzerk/apso/pull/958)).
- Update scalafmt-core to 3.10.5 ([#959](https://github.com/adzerk/apso/pull/959)).
- Update s3, s3-transfer-manager to 2.41.16 ([#960](https://github.com/adzerk/apso/pull/960)).
- Update google-cloud-storage to 2.62.1 ([#961](https://github.com/adzerk/apso/pull/961)).
- Update commons-codec to 1.21.0 ([#962](https://github.com/adzerk/apso/pull/962)).
- Update scalafmt-core to 3.10.6 ([#963](https://github.com/adzerk/apso/pull/963)).
- Update s3, s3-transfer-manager to 2.41.19 ([#964](https://github.com/adzerk/apso/pull/964)).
- Update simplejmx to 2.3 ([#965](https://github.com/adzerk/apso/pull/965)).
- Update simplejmx to 3.1 ([#966](https://github.com/adzerk/apso/pull/966)).
- Update sbt, scripted-plugin to 1.12.2 ([#967](https://github.com/adzerk/apso/pull/967)).
- Update s3, s3-transfer-manager to 2.41.21 ([#968](https://github.com/adzerk/apso/pull/968)).
- Update aws-crt to 0.43.1 ([#969](https://github.com/adzerk/apso/pull/969)).
- Update s3, s3-transfer-manager to 2.41.23 ([#970](https://github.com/adzerk/apso/pull/970)).
- Move modules to a `modules` subdirectory ([#971](https://github.com/adzerk/apso/pull/971)).
- Use `Xsource:3` for Scala 2 builds ([#972](https://github.com/adzerk/apso/pull/972)).
- Remove Scalafix, use Scalafmt for import rewrites and enable Scala 3 rewrites ([#973](https://github.com/adzerk/apso/pull/973)).
- Update s3, s3-transfer-manager to 2.41.24 ([#974](https://github.com/adzerk/apso/pull/974)).
- Update s3, s3-transfer-manager to 2.41.25 ([#975](https://github.com/adzerk/apso/pull/975)).
- Update scalafmt-core to 3.10.7 ([#976](https://github.com/adzerk/apso/pull/976)).
- Update google-cloud-storage to 2.63.0 ([#978](https://github.com/adzerk/apso/pull/978)).
- Update s3, s3-transfer-manager to 2.41.29 ([#979](https://github.com/adzerk/apso/pull/979)).
- Update aws-crt to 0.43.3 ([#980](https://github.com/adzerk/apso/pull/980)).
- Update sbt, scripted-plugin to 1.12.3 ([#981](https://github.com/adzerk/apso/pull/981)).
- Update simplejmx to 3.2 ([#982](https://github.com/adzerk/apso/pull/982)).
- Update s3, s3-transfer-manager to 2.41.31 ([#983](https://github.com/adzerk/apso/pull/983)).
- Update s3, s3-transfer-manager to 2.41.33 ([#984](https://github.com/adzerk/apso/pull/984)).
- Update aws-crt to 0.43.4 ([#985](https://github.com/adzerk/apso/pull/985)).
- Update s3, s3-transfer-manager to 2.41.34 ([#986](https://github.com/adzerk/apso/pull/986)).
- Update typesafe:config to 1.4.6 ([#987](https://github.com/adzerk/apso/pull/987)).
- Update sbt, scripted-plugin to 1.12.4 ([#988](https://github.com/adzerk/apso/pull/988)).
- Update s3, s3-transfer-manager to 2.42.0 ([#989](https://github.com/adzerk/apso/pull/989)).
- Update s3, s3-transfer-manager to 2.42.2 ([#990](https://github.com/adzerk/apso/pull/990)).
- Update google-cloud-storage to 2.64.0 ([#991](https://github.com/adzerk/apso/pull/991)).
- Update s3, s3-transfer-manager to 2.42.4 ([#992](https://github.com/adzerk/apso/pull/992)).
- Update sbt, scripted-plugin to 1.12.5 ([#993](https://github.com/adzerk/apso/pull/993)).
- Update s3, s3-transfer-manager to 2.42.5 ([#994](https://github.com/adzerk/apso/pull/994)).
- Update aws-crt to 0.43.5 ([#995](https://github.com/adzerk/apso/pull/995)).
- Update s3, s3-transfer-manager to 2.42.7 ([#996](https://github.com/adzerk/apso/pull/996)).
- Update aws-crt to 0.43.6 ([#997](https://github.com/adzerk/apso/pull/997)).
- Update joda-time to 2.14.1 ([#998](https://github.com/adzerk/apso/pull/998)).
- Update s3, s3-transfer-manager to 2.42.8 ([#999](https://github.com/adzerk/apso/pull/999)).
- Update aws-crt to 0.43.7 ([#1000](https://github.com/adzerk/apso/pull/1000)).

### Fixed
- `SftpFileDescriptor`: always release lease on close ([#1001](https://github.com/adzerk/apso/pull/1001)).

[0.27.2]: https://github.com/adzerk/apso/compare/v0.27.1...v0.27.2

## [0.27.1] - 2026-01-20

This patch release makes sure the S3 client used underneath the `S3Bucket` data type has cross-region access enabled,
aligning its implementation with what was previously done in 0.26.0.

### Changed
- Remove the developers tag from pom.xml ([#948](https://github.com/adzerk/apso/pull/948)).
- Update s3, s3-transfer-manager to 2.41.8 ([#949](https://github.com/adzerk/apso/pull/949)).
- Update aws-crt to 0.42.2 ([#950](https://github.com/adzerk/apso/pull/950)).
- Update google-cloud-storage to 2.62.0 ([#951](https://github.com/adzerk/apso/pull/951)).
- Update scalafmt-core to 3.10.4 ([#952](https://github.com/adzerk/apso/pull/952)).
- Update s3, s3-transfer-manager to 2.41.10 ([#953](https://github.com/adzerk/apso/pull/953)).

### Fixed
- Enable cross-region access in S3 client ([#954](https://github.com/adzerk/apso/pull/954)).

[0.27.1]: https://github.com/adzerk/apso/compare/v0.27.0...v0.27.1

## [0.27.0] - 2026-01-14

This release updates the AWS SDK to version 2 introducing API breaking changes as the AWS exposed types have changed.
The behavior of the `S3FileDescriptor`, `S3Bucket` and `ConfigCredentialsProvider` should remain the same.

### Changed
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.793 ([#922](https://github.com/adzerk/apso/pull/922)).
- Update google-cloud-storage to 2.59.0 ([#923](https://github.com/adzerk/apso/pull/923)).
- Update sbt-scalafmt to 2.5.6 ([#924](https://github.com/adzerk/apso/pull/924)).
- Update commons-codec to 1.20.0 ([#925](https://github.com/adzerk/apso/pull/925)).
- Update google-cloud-storage to 2.60.0 ([#926](https://github.com/adzerk/apso/pull/926)).
- Update unirest-java-core to 4.6.0 ([#927](https://github.com/adzerk/apso/pull/927)).
- Update pekko-actor, ... to 1.3.0 ([#928](https://github.com/adzerk/apso/pull/928)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.794 ([#929](https://github.com/adzerk/apso/pull/929)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.83 ([#930](https://github.com/adzerk/apso/pull/930)).
- Update scala-library to 2.13.18 ([#931](https://github.com/adzerk/apso/pull/931)).
- Update scalafmt-core to 3.10.2 ([#932](https://github.com/adzerk/apso/pull/932)).
- Update unirest-java-core to 4.7.0 ([#933](https://github.com/adzerk/apso/pull/933)).
- Update mdoc, sbt-mdoc to 2.8.1 ([#934](https://github.com/adzerk/apso/pull/934)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.795 ([#935](https://github.com/adzerk/apso/pull/935)).
- Update pekko-actor, ... to 1.4.0 ([#936](https://github.com/adzerk/apso/pull/936)).
- Update sbt-scalafix to 0.14.5 ([#937](https://github.com/adzerk/apso/pull/937)).
- Update sbt-boilerplate to 0.8.0 ([#938](https://github.com/adzerk/apso/pull/938)).
- Update google-cloud-storage to 2.61.0 ([#939](https://github.com/adzerk/apso/pull/939)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.796 ([#940](https://github.com/adzerk/apso/pull/940)).
- Update mdoc, sbt-mdoc to 2.8.2 ([#941](https://github.com/adzerk/apso/pull/941)).
- Update scalafmt-core to 3.10.3 ([#942](https://github.com/adzerk/apso/pull/942)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.797 ([#943](https://github.com/adzerk/apso/pull/943)).
- Update sbt, scripted-plugin to 1.12.0 ([#944](https://github.com/adzerk/apso/pull/944)).
- Update AWS SDK to version 2 (breaking) ([#945](https://github.com/adzerk/apso/pull/945)).
- Update unirest-java-core to 4.7.1 ([#946](https://github.com/adzerk/apso/pull/946)).

[0.27.0]: https://github.com/adzerk/apso/compare/v0.26.0...v0.27.0

## [0.26.0] - 2025-10-29

This release introduces the `GCSBucket` utility that wraps the Google Cloud Storage (GCS) Java SDK `Storage` interface
to provide a higher-level interface for pushing and pulling files to and from a bucket. It also provides a new
implementation of `FileDescriptor` for GCS named `GCSFileDescriptor`.

### Added
- Add GCSFileDescriptor ([#917](https://github.com/adzerk/apso/pull/917)).

### Changed
- Update sbt, scripted-plugin to 1.11.7 ([#908](https://github.com/adzerk/apso/pull/908)).
- Read the most recent version for the docs from the Changelog ([#911](https://github.com/adzerk/apso/pull/911)).
- Update scala-library to 2.13.17 ([#912](https://github.com/adzerk/apso/pull/912)).
- Update sbt-scalafix to 0.14.4 ([#913](https://github.com/adzerk/apso/pull/913)).
- Update mdoc, sbt-mdoc to 2.8.0 ([#914](https://github.com/adzerk/apso/pull/914)).
- Update scala3-library to 3.3.7 ([#915](https://github.com/adzerk/apso/pull/915)).
- Update scalafmt-core to 3.10.0 ([#916](https://github.com/adzerk/apso/pull/916)).
- Update scalafmt-core to 3.10.1 ([#918](https://github.com/adzerk/apso/pull/918)).
- Update specs2-core, specs2-junit, ... to 4.23.0 ([#919](https://github.com/adzerk/apso/pull/919)).
- Update pekko-http, pekko-http-core, ... to 1.3.0 ([#920](https://github.com/adzerk/apso/pull/920)).

### Fixed
- Fix 0.25.2 changelog ([#910](https://github.com/adzerk/apso/pull/910)).

[0.26.0]: https://github.com/adzerk/apso/compare/v0.25.2...v0.26.0

## [0.25.2] - 2025-10-06

This release introduces a new configuration key, `aws.s3.max-error-retry`, for the maximum number of retry attempts for
failed retryable requests of the S3 client.

### Added
- Add `aws.s3.max-error-retry` config to `S3Bucket` ([#909](https://github.com/adzerk/apso/pull/909)).

### Changed
- Update mdoc version to 0.25.1 ([#892](https://github.com/adzerk/apso/pull/892)).
- Update sbt, scripted-plugin to 1.11.5 ([#893](https://github.com/adzerk/apso/pull/893)).
- Update pekko-actor, ... to 1.2.0 ([#894](https://github.com/adzerk/apso/pull/894)).
- Update unirest-java-core to 4.5.1 ([#895](https://github.com/adzerk/apso/pull/895)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.790 ([#896](https://github.com/adzerk/apso/pull/896)).
- Update aws-java-sdk-s3 to 1.12.791 ([#897](https://github.com/adzerk/apso/pull/897)).
- Update sbt, scripted-plugin to 1.11.6 ([#898](https://github.com/adzerk/apso/pull/898)).
- Update scalacheck to 1.19.0 ([#899](https://github.com/adzerk/apso/pull/899)).
- Update typesafe:config to 1.4.5 ([#900](https://github.com/adzerk/apso/pull/900)).
- Update scala-logging to 3.9.6 ([#901](https://github.com/adzerk/apso/pull/901)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.82 ([#902](https://github.com/adzerk/apso/pull/902)).
- Update scalafmt-core to 3.9.10 ([#903](https://github.com/adzerk/apso/pull/903)).
- Update pekko-actor, ... to 1.2.1 ([#904](https://github.com/adzerk/apso/pull/904)).
- Update specs2-core, specs2-junit, ... to 4.22.0 ([#905](https://github.com/adzerk/apso/pull/905)).
- Update circe-core, circe-generic, ... to 0.14.15 ([#906](https://github.com/adzerk/apso/pull/906)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.792 ([#907](https://github.com/adzerk/apso/pull/907)).

[0.25.2]: https://github.com/adzerk/apso/compare/v0.25.1...v0.25.2

## [0.25.1] - 2025-08-19

This release adds retries to `S3Bucket`'s listing methods - `getObjectsWithMatchingPrefix` and `getFilesInFolder` and
adjusts the retry log levels for transient errors.

### Changed
- Update version mdoc var to 0.25.0 ([#888](https://github.com/adzerk/apso/pull/888)).
- Add retries to `S3Bucket` listing methods ([#889](https://github.com/adzerk/apso/pull/889)).
- Adjust S3 retry log levels for transient errors ([#890](https://github.com/adzerk/apso/pull/890)).

[0.25.1]: https://github.com/adzerk/apso/compare/v0.25.0...v0.25.1

## [0.25.0] - 2025-08-18

In this release, we are removing the `specs2_5` and `specs2_4` modules. This decision is based on the fact that
at this point in time the upstream library exposes equivalent functionality and there is no point in maintaining
a parallel implementation.

> You might be interested in the recommended migration:
> - `CustomMatchers`: reason about `File` and `Serializable` directly.
> - `FutureExtraMatchers`: use [specs2 matchers](https://etorreborre.github.io/specs2/guide/SPECS2-5.5.8/org.specs2.guide.Matchers.html) for `Future`.
> - `JceTestHelper` and `JreVersionTestHelper`: copy [the implementation](https://github.com/adzerk/apso/blob/v0.24.1/specs2_4/src/main/scala/com/kevel/apso/JceTestHelper.scala) to your project if needed.

### Changed
- Update typesafe:config to 1.4.4 ([#874](https://github.com/adzerk/apso/pull/874)).
- Test single element time/date ranges ([#875](https://github.com/adzerk/apso/pull/875)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.788 ([#876](https://github.com/adzerk/apso/pull/876)).
- Update pekko-actor, ... to 1.1.5 ([#877](https://github.com/adzerk/apso/pull/877)).
- Update unirest-java-core to 4.5.0 ([#878](https://github.com/adzerk/apso/pull/878)).
- Fix README Maven Central badge link ([#879](https://github.com/adzerk/apso/pull/879)).
- Update commons-codec to 1.19.0 ([#880](https://github.com/adzerk/apso/pull/880)).
- Update testkit reference in README ([#881](https://github.com/adzerk/apso/pull/881)).
- Update sbt, scripted-plugin to 1.11.4 ([#882](https://github.com/adzerk/apso/pull/882)).
- Update scalafmt-core to 3.9.9 ([#883](https://github.com/adzerk/apso/pull/883)).

### Removed
- Remove redundant methods from testkits ([#884](https://github.com/adzerk/apso/pull/884)).
- Remove test kits ([#886](https://github.com/adzerk/apso/pull/886)).

[0.25.0]: https://github.com/adzerk/apso/compare/v0.24.1...v0.25.0

## [0.24.1] - 2025-07-09

This release updates scala-pool (included in the apso-io module) to 0.5.0. This new version of scala-pool comes with
native support for Scala 3.

### Changed
- Update sbt, scripted-plugin to 1.11.3 ([#869](https://github.com/adzerk/apso/pull/869)).
- Update scala-pool to 0.5.0 ([#870](https://github.com/adzerk/apso/pull/870)).

[0.24.1]: https://github.com/adzerk/apso/compare/v0.24.0...v0.24.1

## [0.24.0] - 2025-07-02
This release adds a module for `specs2` v5 and renames the `testkit` module to keep consistency.

### Added
- Add module for `specs2` v5: `apso-specs2_5` ([#862](https://github.com/adzerk/apso/pull/862)).

### Changed
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.786 ([#857](https://github.com/adzerk/apso/pull/857)).
- Update aws-java-sdk-s3 to 1.12.787 ([#858](https://github.com/adzerk/apso/pull/858)).
- Update pekko-actor, ... to 1.1.4 ([#859](https://github.com/adzerk/apso/pull/859)).
- Update circe-core, circe-generic, ... to 0.14.14 ([#860](https://github.com/adzerk/apso/pull/860)).
- Change deprecated sonatype snapshots repo definition ([#861](https://github.com/adzerk/apso/pull/861)).
- Rename `apso-testkit` module to `apso-specs2_4` ([#862](https://github.com/adzerk/apso/pull/862)).
- Update scalafmt-core to 3.9.8 ([#863](https://github.com/adzerk/apso/pull/863)).
- Update sbt-scalafmt to 2.5.5 ([#864](https://github.com/adzerk/apso/pull/864)).

### Removed
- Remove publish of aggregate root module `apso` ([#867](https://github.com/adzerk/apso/pull/867)).

[0.24.0]: https://github.com/adzerk/apso/compare/v0.23.0...v0.24.0

## [0.23.0] - 2025-06-09

This release removes the dependency on `nscala-time` from apso-time, relying solely on `org.joda.time`'s API. This avoids introducing this dependency to any downstream users.

### Changed
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.783 ([#840](https://github.com/adzerk/apso/pull/840)).
- Update scalafmt-core to 3.9.6 ([#841](https://github.com/adzerk/apso/pull/841)).
- Update sbt-scalafix to 0.14.3 ([#842](https://github.com/adzerk/apso/pull/842)).
- Update scala3-library to 3.3.6 ([#843](https://github.com/adzerk/apso/pull/843)).
- Update unirest-java-core to 4.4.7 ([#844](https://github.com/adzerk/apso/pull/844)).
- Update sshj to 0.40.0 ([#845](https://github.com/adzerk/apso/pull/845)).
- Update pekko-http, pekko-http-core, ... to 1.2.0 ([#846](https://github.com/adzerk/apso/pull/846)).
- Update sbt to 1.11.0 and remove dependency on sbt-sonatype ([#847](https://github.com/adzerk/apso/pull/847)).
- Update scalafmt-core to 3.9.7 ([#850](https://github.com/adzerk/apso/pull/850)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.784 ([#851](https://github.com/adzerk/apso/pull/851)).
- Update sbt, scripted-plugin to 1.11.1 ([#852](https://github.com/adzerk/apso/pull/852)).
- Update aws-java-sdk-s3 to 1.12.785 ([#853](https://github.com/adzerk/apso/pull/853)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.81 ([#854](https://github.com/adzerk/apso/pull/854)).
- Update sbt, scripted-plugin to 1.11.2 ([#855](https://github.com/adzerk/apso/pull/855)).

### Removed
- Remove `nscala-time` dependency ([#849](https://github.com/adzerk/apso/pull/849)).

[0.23.0]: https://github.com/adzerk/apso/compare/v0.22.1...v0.23.0

## [0.22.1] - 2025-04-30

This release reintroduces the `config.Cache.implementation` method in `apso-caching`, now typed in both the cache key
and value and returning a `Scaffeine` instance. This should make lower-level cache usages easier.

### Added
- Add `implementation` method to `apso-caching` config class ([#833](https://github.com/adzerk/apso/pull/833)).

### Changed
- Add `Scaffeine` api mappings ([#835](https://github.com/adzerk/apso/pull/835)).
- Compile API documentation in CI ([#836](https://github.com/adzerk/apso/pull/836)).
- Update scalafmt-core to 3.9.5 ([#838](https://github.com/adzerk/apso/pull/838)).

### Fixed
- Fix non-determinism in CachedFunctionExtrasSpec failure eviction ([#832](https://github.com/adzerk/apso/pull/832)).
- Remove nil crossScalaVersions for root project ([#837](https://github.com/adzerk/apso/pull/837)).

[0.22.1]: https://github.com/adzerk/apso/compare/v0.22.0...v0.22.1

## [0.22.0] - 2025-04-23

This release includes full support for Scala 3, now that `apso-caching` is ported. `apso-caching`'s API has breaking
changes; check the [README](README.md) for the updated documentation.

In addition, the performance of the `flattenedKeyValueSet` in `apso-circe` was improved.

### Added
- Port `apso-caching` to Scaffeine ([#821](https://github.com/adzerk/apso/pull/821)).
- Start cross-compiling apso-caching to Scala 3 ([#827](https://github.com/adzerk/apso/pull/827)).

### Changed
- Update sbt-mdoc to 2.7.0 ([#822](https://github.com/adzerk/apso/pull/822)).
- Use builders and avoid Sets in flattenedKeyValueSet ([#825](https://github.com/adzerk/apso/pull/825)).
- Avoid specifying a default value for the maximum cache size ([#826](https://github.com/adzerk/apso/pull/826)).
- Update sbt-mdoc to 2.7.1 ([#828](https://github.com/adzerk/apso/pull/828)).
- Update unirest-java-core to 4.4.6 ([#829](https://github.com/adzerk/apso/pull/829)).
- Update circe-core, circe-generic, ... to 0.14.13 ([#830](https://github.com/adzerk/apso/pull/830)).

### Removed
- Remove LruCache ([#818](https://github.com/adzerk/apso/pull/818)).
- Remove `scala-collection-compat` dependency listing ([#824](https://github.com/adzerk/apso/pull/824)).

[0.22.0]: https://github.com/adzerk/apso/compare/v0.21.1...v0.22.0

## [0.21.1] - 2025-04-09

This is a patch release towards 0.22.0, in which we expect to have full support for Scala 3. We have started
cross-publishing most modules to Scala 3. Currently, only apso-caching is not yet available in Scala 3.

In this release we have dropped the apso-elasticsearch module. It's usefulness was debatable since it was pinned to a
specific Elasticsearch version.

We have also improved the implementation of the `list` method of `S3FileDescriptor`, making it much faster in
those scenarios where a bucket contains multiple files.

### Added
- Start cross-compiling most modules to Scala 3 ([#807](https://github.com/adzerk/apso/pull/807)).

### Changed
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.778 ([#758](https://github.com/adzerk/apso/pull/758)).
- Update log4j-core, log4j-slf4j-impl to 2.24.2 ([#760](https://github.com/adzerk/apso/pull/760)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.779 ([#761](https://github.com/adzerk/apso/pull/761)).
- Update sbt, scripted-plugin to 1.10.6 ([#762](https://github.com/adzerk/apso/pull/762)).
- Update sbt-pgp to 2.3.1 ([#763](https://github.com/adzerk/apso/pull/763)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.780 ([#764](https://github.com/adzerk/apso/pull/764)).
- Update log4j-core, log4j-slf4j-impl to 2.24.3 ([#765](https://github.com/adzerk/apso/pull/765)).
- Update sbt-mdoc to 2.6.2 ([#766](https://github.com/adzerk/apso/pull/766)).
- Update sbt, scripted-plugin to 1.10.7 ([#767](https://github.com/adzerk/apso/pull/767)).
- Install sbt in GitHub actions ([#768](https://github.com/adzerk/apso/pull/768)).
- Update commons-codec to 1.17.2 ([#769](https://github.com/adzerk/apso/pull/769)).
- Update pekko-actor, ... to 1.1.3 ([#770](https://github.com/adzerk/apso/pull/770)).
- Update nscala-time to 3.0.0 ([#771](https://github.com/adzerk/apso/pull/771)).
- Update sbt-scalafmt to 2.5.3 ([#772](https://github.com/adzerk/apso/pull/772)).
- Update scalafmt-core to 3.8.4 ([#773](https://github.com/adzerk/apso/pull/773)).
- Update sbt-scalafix to 0.14.0 ([#774](https://github.com/adzerk/apso/pull/774)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.80 ([#775](https://github.com/adzerk/apso/pull/775)).
- Update scala-library to 2.13.16 ([#776](https://github.com/adzerk/apso/pull/776)).
- Update sbt-scalafmt to 2.5.4 ([#777](https://github.com/adzerk/apso/pull/777)).
- Update scalafmt-core to 3.8.5 ([#778](https://github.com/adzerk/apso/pull/778)).
- Update cats-core to 2.13.0 ([#779](https://github.com/adzerk/apso/pull/779)).
- Update scalafmt-core to 3.8.6 ([#780](https://github.com/adzerk/apso/pull/780)).
- Update commons-codec to 1.18.0 ([#782](https://github.com/adzerk/apso/pull/782)).
- Update joda-time to 2.13.1 ([#783](https://github.com/adzerk/apso/pull/783)).
- Update scala-collection-compat to 2.13.0 ([#784](https://github.com/adzerk/apso/pull/784)).
- Update sbt-mdoc to 2.6.3 ([#785](https://github.com/adzerk/apso/pull/785)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.781 ([#786](https://github.com/adzerk/apso/pull/786)).
- Update sbt-mdoc to 2.6.4 ([#787](https://github.com/adzerk/apso/pull/787)).
- Update scalafmt-core to 3.9.0 ([#788](https://github.com/adzerk/apso/pull/788)).
- Update SCM connection string ([#789](https://github.com/adzerk/apso/pull/789)).
- Update sbt-scalafix to 0.14.2 ([#790](https://github.com/adzerk/apso/pull/790)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.782 ([#791](https://github.com/adzerk/apso/pull/791)).
- Update scalafmt-core to 3.9.1 ([#792](https://github.com/adzerk/apso/pull/792)).
- Update scalafmt-core to 3.9.2 ([#793](https://github.com/adzerk/apso/pull/793)).
- Update shapeless to 2.3.13 ([#794](https://github.com/adzerk/apso/pull/794)).
- Update sbt, scripted-plugin to 1.10.8 ([#795](https://github.com/adzerk/apso/pull/795)).
- Update sbt, scripted-plugin to 1.10.10 ([#796](https://github.com/adzerk/apso/pull/796)).
- Update scalafmt-core to 3.9.3 ([#797](https://github.com/adzerk/apso/pull/797)).
- Update scalafmt-core to 3.9.4 ([#798](https://github.com/adzerk/apso/pull/798)).
- Update circe-core, circe-generic, ... to 0.14.12 ([#799](https://github.com/adzerk/apso/pull/799)).
- Update sbt, scripted-plugin to 1.10.11 ([#800](https://github.com/adzerk/apso/pull/800)).
- Update sbt-mdoc to 2.6.5 ([#801](https://github.com/adzerk/apso/pull/801)).
- Update specs2-common, specs2-core, ... to 4.21.0 ([#802](https://github.com/adzerk/apso/pull/802)).
- Have a single build.sbt file ([#803](https://github.com/adzerk/apso/pull/803)).
- Move elasticsearch-pekko to elasticsearch ([#806](https://github.com/adzerk/apso/pull/806)).
- Update joda-time to 2.14.0 ([#817](https://github.com/adzerk/apso/pull/817)).

### Removed
- Remove Guava option from apso-caching ([#810](https://github.com/adzerk/apso/pull/810)).
- Remove apso-elasticsearch ([#811](https://github.com/adzerk/apso/pull/811)).
- Drop support for Scala 2.12 ([#813](https://github.com/adzerk/apso/pull/813)).
- Remove custom `Timestamp` implementation from `caching` ([#814](https://github.com/adzerk/apso/pull/814)).

### Fixed
- Make fromFullPaths tail recursive ([#759](https://github.com/adzerk/apso/pull/759)).
- Fix CI badge ([#781](https://github.com/adzerk/apso/pull/781)).
- Remove Scala Steward pins related to Elasticsearch dependencies ([#816](https://github.com/adzerk/apso/pull/816)).
- Avoid fetching all prefixes when listing S3 files under a directory ([#819](https://github.com/adzerk/apso/pull/819)).

[0.21.1]: https://github.com/adzerk/apso/compare/v0.21.0...v0.21.1

## [0.21.0] - 2024-11-06

In this release we have added a `uri` method to the `FileDescriptor` data type. The `uri` method can be used to produce
a `java.net.URI` from a `FileDescriptor`.

```scala
import com.kevel.apso.io._

val localFD = FileDescriptor("file:///tmp/one/two/three")
localFD.uri
// Returns java.net.URI = file:///tmp/one/two/three

val s3FD = FileDescriptor("s3://my-bucket/key")
s3FD.uri
// Returns java.net.URI = s3://my-bucket/key
```

### Added
- Add a `uri` method to `FileDescriptor` ([#756](https://github.com/adzerk/apso/pull/756)).

### Changed
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.776 ([#749](https://github.com/adzerk/apso/pull/749)).
- Update sbt, scripted-plugin to 1.10.3 ([#750](https://github.com/adzerk/apso/pull/750)).
- Update aws-java-sdk-s3 to 1.12.777 ([#751](https://github.com/adzerk/apso/pull/751)).
- Update sbt, scripted-plugin to 1.10.4 ([#752](https://github.com/adzerk/apso/pull/752)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.79 ([#753](https://github.com/adzerk/apso/pull/753)).
- Update unirest-java-core to 4.4.5 ([#754](https://github.com/adzerk/apso/pull/754)).
- Update sbt, scripted-plugin to 1.10.5 ([#755](https://github.com/adzerk/apso/pull/755)).

[0.21.0]: https://github.com/adzerk/apso/compare/v0.20.0...v0.21.0

## [0.20.0] - 2024-10-16

This release is an exact copy of v0.19.7, but now published under the `com.kevel` namespace.

[0.20.0]: https://github.com/adzerk/apso/compare/v0.19.7...v0.20.0

## [0.19.7] - 2024-10-16

This release includes some bug fixes and dependency updates. It will also be last version of Apso published under the
`com.velocidi` namespace. Future releases will start using the `com.kevel` namespace.

### Added
- Force empty line after top-level package statement ([#727](https://github.com/adzerk/apso/pull/727)).

### Changed
- Update shapeless to 2.3.12 ([#680](https://github.com/adzerk/apso/pull/680)).
- Update aws-java-sdk-core to 1.12.726 ([#681](https://github.com/adzerk/apso/pull/681)).
- Update aws-java-sdk-core to 1.12.731 ([#683](https://github.com/adzerk/apso/pull/683)).
- Update cats-core to 2.12.0 ([#684](https://github.com/adzerk/apso/pull/684)).
- Update aws-java-sdk-s3 to 1.12.733 ([#685](https://github.com/adzerk/apso/pull/685)).
- Update aws-java-sdk-s3 to 1.12.739 ([#687](https://github.com/adzerk/apso/pull/687)).
- Update specs2-common, specs2-core, ... to 4.20.7 ([#688](https://github.com/adzerk/apso/pull/688)).
- Update aws-java-sdk-core to 1.12.742 ([#689](https://github.com/adzerk/apso/pull/689)).
- Update aws-java-sdk-s3 to 1.12.744 ([#690](https://github.com/adzerk/apso/pull/690)).
- Update scalafmt-core to 3.8.2 ([#691](https://github.com/adzerk/apso/pull/691)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.748 ([#696](https://github.com/adzerk/apso/pull/696)).
- Update circe-core, circe-generic, ... to 0.14.8 ([#697](https://github.com/adzerk/apso/pull/697)).
- Update sbt-mdoc to 2.5.3 ([#698](https://github.com/adzerk/apso/pull/698)).
- Update scalatest-core to 3.2.19 ([#699](https://github.com/adzerk/apso/pull/699)).
- Update aws-java-sdk-s3 to 1.12.750 ([#700](https://github.com/adzerk/apso/pull/700)).
- Update pekko-actor, ... to 1.0.3 ([#701](https://github.com/adzerk/apso/pull/701)).
- Update sbt-sonatype to 3.11.0 ([#702](https://github.com/adzerk/apso/pull/702)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.756 ([#703](https://github.com/adzerk/apso/pull/703)).
- Update circe-core, circe-generic, ... to 0.14.9 ([#704](https://github.com/adzerk/apso/pull/704)).
- Update aws-java-sdk-s3 to 1.12.759 ([#705](https://github.com/adzerk/apso/pull/705)).
- Update sbt to 1.10.1 ([#706](https://github.com/adzerk/apso/pull/706)).
- Update sbt-mdoc to 2.5.4 ([#707](https://github.com/adzerk/apso/pull/707)).
- Update specs2-common, specs2-core, ... to 4.20.8 ([#708](https://github.com/adzerk/apso/pull/708)).
- Update aws-java-sdk-core to 1.12.761 ([#709](https://github.com/adzerk/apso/pull/709)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.762 ([#710](https://github.com/adzerk/apso/pull/710)).
- Update commons-codec to 1.17.1 ([#711](https://github.com/adzerk/apso/pull/711)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.765 ([#712](https://github.com/adzerk/apso/pull/712)).
- Update unirest-java-core to 4.4.4 ([#713](https://github.com/adzerk/apso/pull/713)).
- Update scalafmt-core to 3.8.3 ([#714](https://github.com/adzerk/apso/pull/714)).
- Update sbt-sonatype to 3.11.1 ([#715](https://github.com/adzerk/apso/pull/715)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.767 ([#716](https://github.com/adzerk/apso/pull/716)).
- Update sbt-sonatype to 3.11.2 ([#717](https://github.com/adzerk/apso/pull/717)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.768 ([#718](https://github.com/adzerk/apso/pull/718)).
- Update aws-java-sdk-s3 to 1.12.769 ([#719](https://github.com/adzerk/apso/pull/719)).
- Update sbt-sonatype to 3.11.3 ([#720](https://github.com/adzerk/apso/pull/720)).
- Update aws-java-sdk-core to 1.12.770 ([#721](https://github.com/adzerk/apso/pull/721)).
- Update pekko-actor, ... to 1.1.0 ([#722](https://github.com/adzerk/apso/pull/722)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.771 ([#723](https://github.com/adzerk/apso/pull/723)).
- Update scala-library to 2.12.20 ([#724](https://github.com/adzerk/apso/pull/724)).
- Update circe-core, circe-generic, ... to 0.14.10 ([#725](https://github.com/adzerk/apso/pull/725)).
- Update log4j-core, log4j-slf4j-impl to 2.24.0 ([#726](https://github.com/adzerk/apso/pull/726)).
- Update aws-java-sdk-s3 to 1.12.772 ([#728](https://github.com/adzerk/apso/pull/728)).
- Update sshj to 0.39.0 ([#729](https://github.com/adzerk/apso/pull/729)).
- Update pekko-actor, ... to 1.1.1 ([#730](https://github.com/adzerk/apso/pull/730)).
- Update joda-time to 2.13.0 ([#731](https://github.com/adzerk/apso/pull/731)).
- Update sbt to 1.10.2 ([#732](https://github.com/adzerk/apso/pull/732)).
- Update scalacheck to 1.18.1 ([#733](https://github.com/adzerk/apso/pull/733)).
- Update sbt-mdoc to 2.6.0 ([#734](https://github.com/adzerk/apso/pull/734)).
- Update sbt-mdoc to 2.6.1 ([#735](https://github.com/adzerk/apso/pull/735)).
- Update scala-library to 2.13.15 ([#736](https://github.com/adzerk/apso/pull/736)).
- Update sbt-scalafix to 0.13.0 ([#737](https://github.com/adzerk/apso/pull/737)).
- Update nscala-time to 2.34.0 ([#738](https://github.com/adzerk/apso/pull/738)).
- Update log4j-core, log4j-slf4j-impl to 2.24.1 ([#739](https://github.com/adzerk/apso/pull/739)).
- Update pekko-http, pekko-http-core, ... to 1.1.0 ([#740](https://github.com/adzerk/apso/pull/740)).
- Update aws-java-sdk-core, aws-java-sdk-s3 to 1.12.773 ([#741](https://github.com/adzerk/apso/pull/741)).
- Update sbt-pgp to 2.3.0 ([#742](https://github.com/adzerk/apso/pull/742)).
- Update pekko-actor-testkit-typed to 1.1.2 ([#743](https://github.com/adzerk/apso/pull/743)).
- Update sbt-sonatype to 3.12.0 ([#744](https://github.com/adzerk/apso/pull/744)).
- Update sbt-sonatype to 3.12.2 ([#746](https://github.com/adzerk/apso/pull/746)).
- Update specs2-common, specs2-core, ... to 4.20.9 ([#747](https://github.com/adzerk/apso/pull/747)).

### Removed
- Remove the coursier/cache-action step ([#695](https://github.com/adzerk/apso/pull/695)).

### Fixed
- Fix race condition in LruCache when handling exceptions ([#692](https://github.com/adzerk/apso/pull/692)).
- Fix `ValueMagnet` implicit conversion from `Any` ([#693](https://github.com/adzerk/apso/pull/693)).
- Fix release date of 0.19.6 in the Changelog ([#694](https://github.com/adzerk/apso/pull/694)).

[0.19.7]: https://github.com/adzerk/apso/compare/v0.19.6...v0.19.7

## [0.19.6] - 2024-05-17

This release introduces a new configuration key, `aws.s3.max-connections`, for the maximum allowed connections of the S3
client.

### Added
- Add `aws.s3.max-connections` setting for S3 client ([#677](https://github.com/adzerk/apso/pull/677)).

[0.19.6]: https://github.com/adzerk/apso/compare/v0.19.5...v0.19.6

## [0.19.5] - 2024-05-02

This is a maintenance release focused on the update of [Bouncy Castle's](https://www.bouncycastle.org/) libraries
provided in apso-io, dealing with CVE-2024-29857, CVE-2024-30171, CVE-2024-30172 and SNYK-JAVA-ORGBOUNCYCASTLE-6612984.

### Security
- Override `bcprov-jdk18on` transient dependency ([#663](https://github.com/adzerk/apso/pull/663)).

[0.19.5]: https://github.com/adzerk/apso/compare/v0.19.4...v0.19.5

## [0.19.4] - 2024-04-29

This is a maintenance release focused on dependency updates and security fixes. Most notably, this release updates the
version of jackson-databind, which fixes CVE-2022-42004, CVE-2022-42003 and CVE-2020-36518.

### Changed
- Minor dependency updates.

### Security
- Force eviction of jackson-databind 2.13.1 ([#660](https://github.com/adzerk/apso/pull/660)).

[0.19.4]: https://github.com/adzerk/apso/compare/v0.19.3...v0.19.4

## [0.19.3] - 2024-02-26

### Added
- Add `utcLocalDateTime` to `ApsoTimeDateTime` ([#628](https://github.com/adzerk/apso/pull/628)).

### Changed
- Minor dependency updates.

[0.19.3]: https://github.com/adzerk/apso/compare/v0.19.2...v0.19.3

## [0.19.2] - 2024-02-20

This release focuses on the addition of new Pekko modules, along with multiple performance improvements.

It also fixes some issues with the retry logic when calling S3, where some errors were not being retried.

### Added
- Add Pekko subprojects ([#616](https://github.com/adzerk/apso/pull/616)).

### Changed
- Ensure that all classes are compiled with Java 11 bytecode ([#621](https://github.com/adzerk/apso/pull/621)).
- Minor dependency updates.

### Fixed
- Fix compilation for Java 19+ ([#611](https://github.com/adzerk/apso/pull/611)).
- Small improvement to JsonConvert performance ([#612](https://github.com/adzerk/apso/pull/612)).
- Improve retry logic with S3 client ([#613](https://github.com/adzerk/apso/pull/613).
- Mark Retry sleep as blocking ([#614](https://github.com/adzerk/apso/pull/614)).
- Improvement to JsonConvert performance 2.0 ([#615](https://github.com/adzerk/apso/pull/615)).
- Performance improvements converting Java Map to Json ([#622](https://github.com/adzerk/apso/pull/622)).

[0.19.2]: https://github.com/adzerk/apso/compare/v0.19.1...v0.19.2

## [0.19.1] - 2023-11-30

This release focuses on starting to use Java 11 and updating dependencies.
The most notable dependency update is Unirest, to version 4.2.0, which solves concurrency issues when using `W`.

### Changed
- Update Unirest to version 4.2.0 ([#583](https://github.com/adzerk/apso/pull/583)).
- Start using Java 11 ([#584](https://github.com/adzerk/apso/pull/584)).
- Update other dependencies.

[0.19.1]: https://github.com/adzerk/apso/compare/v0.19.0...v0.19.1

## [0.19.0] - 2023-10-07

This release focus mostly on updating dependencies and cleaning up code around apso-elasticsearch project.

Most notably, we deprecated `CompositeIterator` and improved method signature typing as part of our
[scala version update](https://github.com/adzerk/apso/pull/488). We also dropped `ElasticsearchTestkit` and the
apso-log project. Together, these modifications should allow users of this library to have less dependency update
conflicts and provide easier update paths for Scala 3 while we wait for a release of Apso in Scala 3.
`ElasticsearchBulkInserter` was modified to rely on `ActorLogging` instead of `scala-logging` (through apso-log) which
represented a blocker for Scala 3 projects cross-compiling with Scala 2.13 and having apso-elasticsearch as a
dependency.

Users of apso-log should migrate to [scala-logging](https://github.com/lightbend-labs/scala-logging) which provides
`LazyLogging` and `StrictLogging` traits providing the same functionality of `Logging` and `StrictLogging` in Apso,
respectively, while being available for Scala 2.13 and 3.

Several dependencies were update to their latest versions. You can see all the dependencies and their versions in
[here](https://github.com/adzerk/apso/blob/v0.19.0/project/Dependencies.scala).

### Changed
- Stop depending on `scala-logging` for logging purposes inside `ElasticsearchBulkInserter` and use  `ActorLogging` instead ([#550](https://github.com/adzerk/apso/pull/550)).
- Update Scala version to 2.13.12 ([#540](https://github.com/adzerk/apso/pull/540)).
- Update other dependencies.

### Deprecated
- Deprecate `CompositeIterator` ([#488](https://github.com/adzerk/apso/pull/488)).

### Removed
- Remove Elasticsearch TestKit ([#490](https://github.com/adzerk/apso/pull/490)).
- Drop apso-log project ([#549](https://github.com/adzerk/apso/pull/549)).

[0.19.0]: https://github.com/adzerk/apso/compare/v0.18.8...v0.19.0

## [0.18.8] - 2023-04-27

This release includes several dependency updates, some updates to make existing APIs friendlier and a change to a
`Decoder` for extra flexibility.

We have updated the `Retry` API to make it more convenient to override the default timeout in between sleeps. We
previously had to do something like the following:

```scala
Retry.retry(maxRetries = 5, inBetweenSleep = Some(2.seconds))(f)
```

But are now able to provide a duration directly, without wrapping it in an `Option`:

```scala
Retry.retry(maxRetries = 5, inBetweenSleep = 2.seconds)(f)
```

We have also promoted the SFTP file descriptor credentials from a tuple to a dedicated data type:

```scala
case class Credentials(host: String, port: String, auth: Either[Identity, String])
```

Additionally, the `Decoder` for [Squants](https://github.com/typelevel/squants)'s `Currency` was updated to become case
insensitive. This means that, for example, both `"usd"` and `"USD"` now decode to the same `USD` currency.

### Changed
- Update circe-core, circe-generic, circe-literal, circe-parser to 0.14.5 ([#441](https://github.com/adzerk/apso/pull/441)).
- Update simplejmx to 2.2 ([#443](https://github.com/adzerk/apso/pull/443)).
- Add `SFTP` file descriptor credentials ([#449](https://github.com/adzerk/apso/pull/449)).
- Enchance `Retry` API ([#450](https://github.com/adzerk/apso/pull/450)).
- Update joda-time to 2.12.5 ([#458](https://github.com/adzerk/apso/pull/458)).
- Update bcpkix-jdk18on, bcprov-jdk18on to 1.73 ([#463](https://github.com/adzerk/apso/pull/463)).
- Update aws-java-sdk-core to 1.12.450 ([#464](https://github.com/adzerk/apso/pull/464)).
- Make the `Decoder` for `Currency` case insensitive ([#467](https://github.com/adzerk/apso/pull/467)).
- Update aws-java-sdk-s3 to 1.12.457 ([#468](https://github.com/adzerk/apso/pull/468)).
- Update scala-collection-compat to 2.10.0 ([#469](https://github.com/adzerk/apso/pull/469)).

[0.18.8]: https://github.com/adzerk/apso/compare/v0.18.7...v0.18.8

## [0.18.7] - 2023-02-28

### Changed
- Update elasticsearch-related dependencies to `7.16.x` ([#432](https://github.com/adzerk/apso/pull/432)).

[0.18.7]: https://github.com/adzerk/apso/compare/v0.18.6...v0.18.7

## [0.18.6] - 2023-02-22

### Changed
- Update elasticsearch-related dependencies to the most recent version within the `7.x.x` major version ([#427](https://github.com/adzerk/apso/pull/427)).
- Other dependency updates.

[0.18.6]: https://github.com/adzerk/apso/compare/v0.18.5...v0.18.6

## [0.18.4] - 2022-05-20

### Changed
- Disable some Elasticsearch features on ElasticsearchTestKit ([#262](https://github.com/adzerk/apso/pull/262)).
- Allow Elasticsearch base path to be overridden on ElasticsearchTestKit ([#263](https://github.com/adzerk/apso/pull/263)).
- Dependency updates.

[0.18.4]: https://github.com/adzerk/apso/compare/v0.18.3...v0.18.4

## [0.18.3] - 2022-05-11

This is a maintenance release, with only dependency updates.

[0.18.3]: https://github.com/adzerk/apso/compare/v0.18.2...v0.18.3

## [0.18.2] - 2022-02-24

### Removed
- Remove Log4j dependency from apso-log ([#153](https://github.com/adzerk/apso/pull/153)).
- Remove TryWith in favor of scala 2.13 native resource management tools ([#187](https://github.com/adzerk/apso/pull/187)).

[0.18.2]: https://github.com/adzerk/apso/compare/v0.18.1...v0.18.2

## [0.18.1] - 2021-07-06

This is the first version with a Changelog, albeit not being the first version of Apso.

### Changed
- Update Scala, dependencies and plugins versions ([#142](https://github.com/adzerk/apso/pull/142)).

[0.18.1]: https://github.com/adzerk/apso/compare/v0.18.0...v0.18.1

***

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
