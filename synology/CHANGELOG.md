# Changelog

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

Rebuilt with CLI 0.54.20 and the pinned official Jellyfin 12.4 image.

## 12.4-0013

- en: Fix the blank shared-folder list in the install wizard on DSM 7.2.1
- zh-TW: 修正 DSM 7.2.1 安裝精靈的共用資料夾清單空白問題
- zh-CN: 修复 DSM 7.2.1 安装向导中的共享文件夹列表为空的问题
- ja: DSM 7.2.1 のインストールウィザードで共有フォルダー一覧が空になる問題を修正
- ko: DSM 7.2.1 설치 마법사에서 공유 폴더 목록이 비어 있는 문제 수정
- de: Leere Liste der freigegebenen Ordner im Installationsassistenten unter DSM 7.2.1 beheben
- fr: Corriger la liste vide des dossiers partagés dans l’assistant d’installation sous DSM 7.2.1
- es: Corregir la lista vacía de carpetas compartidas en el asistente de instalación en DSM 7.2.1
- it: Correggere l’elenco vuoto delle cartelle condivise nella procedura guidata di installazione su DSM 7.2.1

Rebuilt with CLI 0.54.17 and the pinned official Jellyfin 12.4 image.
The legacy shared-folder dropdown now shows folder names so they can be selected.

## 12.4-0012

- en: Improve installation reliability in Package Center
- zh-TW: 提升在套件中心安裝的穩定性
- zh-CN: 提升在套件中心安装的稳定性
- ja: パッケージセンターでのインストールの安定性を向上
- ko: 패키지 센터에서의 설치 안정성 향상
- de: Zuverlässigkeit der Installation im Paket-Zentrum verbessern
- fr: Améliorer la fiabilité de l’installation dans le Centre de paquets
- es: Mejorar la fiabilidad de la instalación en el Centro de paquetes
- it: Migliorare l’affidabilità dell’installazione nel Centro pacchetti

Rebuilt with CLI 0.53.16. Installation no longer reloads nginx; nginx is
reloaded only on start and stop. SDK/App 0.53.25 and the official image are unchanged.

## 12.4-0011

- en: Keep temporary files on disk instead of memory
- zh-TW: 暫存檔改存於磁碟而非記憶體
- zh-CN: 临时文件改存于磁盘而非内存
- ja: 一時ファイルをメモリーではなくディスクに保存
- ko: 임시 파일을 메모리 대신 디스크에 저장
- de: Temporäre Dateien auf dem Datenträger statt im Arbeitsspeicher ablegen
- fr: Conserver les fichiers temporaires sur le disque plutôt qu’en mémoire

Rebuilt with SDK/App 0.53.25, CLI 0.52.16 and executor v0.53.6. `/tmp` is SDK
disk scratch instead of a memory tmpfs.

## 12.4-0010

Select media subfolders with SDK 0.53.23 and CLI 0.52.15; retain existing share selections on upgrade


## 12.4-0008

- en: Fix DSM sign-in when opening over HTTP
- zh-TW: 修正以 HTTP 開啟時的 DSM 登入
- zh-CN: 修复通过 HTTP 打开时的 DSM 登录
- ja: HTTP で開いた場合の DSM ログインを修正
- ko: HTTP로 열 때 DSM 로그인 수정
- de: DSM-Anmeldung beim Öffnen über HTTP korrigiert
- fr: Corriger la connexion DSM lors de l’ouverture via HTTP

## 12.4-0006

- en: Install wizard: port conflicts only warn; shared folder selection fixed
- zh-TW: 安裝精靈：連接埠衝突僅顯示警告，並修正共用資料夾選擇
- zh-CN: 安装向导：端口冲突仅显示警告，并修复共享文件夹选择
- de: Installationsassistent: Portkonflikte werden nur als Warnung angezeigt; Auswahl freigegebener Ordner korrigiert
- fr: Assistant d’installation : les conflits de ports affichent seulement un avertissement ; sélection des dossiers partagés corrigée
- ja: インストールウィザード：ポート競合は警告のみ表示し、共有フォルダーの選択を修正
- ko: 설치 마법사: 포트 충돌은 경고만 표시하며 공유 폴더 선택 수정

## 12.4-0005

- Use CLI 0.47.1 and SDK/App 0.46.1 for existing shared-folder grants through DSM data-share and Package Center upgrade dispatch
- Retain the upstream application, data layout and entry policy
- Shared folders, files and package-account ACLs are retained on uninstall by DSM

## 12.4-0004

- Serve Jellyfin through the fixed DSM path `/synopkgland/SynoPkgJellyfin/`
- Configure the native BaseUrl, bootstrap API, login branding and health probes consistently
- Preserve OIDC, DSM App privilege, native authentication exceptions and retained data
- Pin CLI 0.43.0, SDK/App 0.43.1, templates 0.38.0 and executor v0.39.0

## 12.4-0003

- Rebuild unchanged Jellyfin 12.4 with CLI 0.42.2 and SDK/App 0.42.0
- Refresh the recorded UI pin to 0.19.2; Jellyfin does not use the UI kit
- Preserve DSM App privilege, OIDC identity, media access and retained data


## 12.2-0011: SDK entry-gate migration

Built with SDK/App/templates 0.32.0, CLI 0.34.0 and executor v0.32.0.
Every request retains the DSM entry gate. No upstream-authenticated path exceptions are enabled in this build.
Protected executor payloads changed: administrator approval is required again after upgrading.
No NAS installation or device acceptance was performed for this rebuild.

## 12.2-0008

- Improve opening the App from the DSM menu and external access settings
- 改善從 DSM 選單開啟 App 與外網存取設定
