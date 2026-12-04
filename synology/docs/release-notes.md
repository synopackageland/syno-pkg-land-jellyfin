## 12.4-0014

- en: Fix loading of the shared-folder list in the install and upgrade wizards on DSM versions earlier than 7.2.2
- zh-TW: 修正 DSM 7.2.2 以前版本的安裝與升級精靈無法載入共用資料夾清單的問題
- zh-CN: 修复 DSM 7.2.2 之前版本的安装和升级向导无法加载共享文件夹列表的问题
- ja: DSM 7.2.2 より前のバージョンでインストールおよびアップグレードウィザードに共有フォルダー一覧が読み込まれない問題を修正
- ko: DSM 7.2.2 이전 버전의 설치 및 업그레이드 마법사에서 공유 폴더 목록이 로드되지 않는 문제 수정
- de: Fehler beim Laden der Liste freigegebener Ordner im Installations- und Upgrade-Assistenten unter DSM-Versionen vor 7.2.2 beheben
- fr: Corriger le chargement de la liste des dossiers partagés dans les assistants d’installation et de mise à niveau sur les versions de DSM antérieures à 7.2.2
- es: Corregir la carga de la lista de carpetas compartidas en los asistentes de instalación y actualización en versiones de DSM anteriores a 7.2.2
- it: Correggere il caricamento dell’elenco delle cartelle condivise nelle procedure guidate di installazione e aggiornamento nelle versioni di DSM precedenti alla 7.2.2

## 12.4-0009

DSM sign-in callbacks now follow the HTTP or HTTPS origin used to open Jellyfin
HTTP remains available with an unencrypted-connection warning, without forced HTTPS redirection
Upgrades refresh retained SSO provider settings to remove the previous HTTPS override
The upstream version, official image, pinned SSO plugin and package UID runtime are unchanged
An additional restart failed before the package start script; a retained-data reinstall restored service
See validation for the unresolved lifecycle observation

## 12.4-0006

Install wizard: port conflicts only warn; shared folder selection fixed

Rebuilt with CLI 0.47.4; SDK/UI pins retained. No tests, NAS installs or live checks were run
Approval retention is unknown because the current inspector rejects the previous release’s legacy wizard baseline

# Release notes

## 12.4-0004

Open Jellyfin at `/synopkgland/SynoPkgJellyfin/` on the DSM HTTPS origin
The public gateway port is removed; only the loopback OIDC issuer remains configurable
The official image, SSO plugin, DSM App privilege and native user data are retained

## 12.4-0003

Rebuild unchanged upstream Jellyfin 12.4 with published CLI 0.42.2, SDK/App
0.42.0 and executor/v0.42.0. The recorded UI pin is 0.19.2; Jellyfin uses its
own upstream UI. The wrapper templates dependency remains 0.35.5; the CLI
resolves its own templates 0.37.0. Entry and OIDC policies remain unchanged.
See [validation](validation.md) for this artifact's device acceptance boundary.

## 12.2-0012

Built with published SDK/App/templates 0.32.0, CLI 0.34.0 and executor v0.32.0.
The fixed client prefixes in the README use upstream authentication; browser
entry and every unlisted route retain the existing DSM gate. Entry and login
policy are unchanged. Protected executors require administrator approval.
Mobile/native first-login and deployed client acceptance remain unverified.
See [mobile and native clients](../README.md#mobile-and-native-clients) for the
exact prefix list, upstream credentials, revocation and client limitations.
