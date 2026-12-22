![Bootloader Unlock: Wall of Shame](https://raw.githubusercontent.com/zenfyrdev/bootloader-unlock-wall-of-shame/main/ru/banner_ru.png)

Отслеживаем компании, которые «заботятся о ваших данных 🥺»

[Переключиться на английский оригинал](../README.md)

![Terrible](https://raw.githubusercontent.com/zenfyrdev/bootloader-unlock-wall-of-shame/main/ru/terrible_ru.svg)
[![License CC BY-NC-SA](https://raw.githubusercontent.com/zenfyrdev/bootloader-unlock-wall-of-shame/main/ru/CC-BY-NC-SA-4.0_ru.svg)](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/LICENSE)

<details><summary>Зеркала</summary>
<p>

- GitHub: https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame
- Codeberg: https://codeberg.org/zenfyr/bootloader-unlock-wall-of-shame
- tangled: https://tangled.sh/did:plc:rjhjcb3rgdsmdr6ykywuh63z/bootloader-unlock-wall-of-shame

</p>
</details>
Обратите внимание, что issues, pull requests и обсуждения на Codeberg и tangled не отслеживаются. Пожалуйста, используйте GitHub.

## Что это?

Большинство устройств Android поставляются с заблокированным загрузчиком (ABL). Это означает, что с момента включения устройство проверяет каждый загружаемый образ по известным доверенным ключам.

Разблокировка загрузчика позволяет устройству загружать образы, подписанные недоверенными ключами или вовсе не подписанные: например, кастомные ОС, ядра и recovery.

В основном за это отвечает [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot) — система, похожая на [UEFI Secure Boot](https://uefi.org/specs/UEFI/2.9_A/32_Secure_Boot_and_Driver_Signing.html#secure-boot-and-driver-signing). AVB предотвращает загрузку системы при повреждении или попытке компрометации, что *хорошо*, если владелец устройства может отключить проверку и добавить собственные ключи.

## Зачем?

К сожалению, многие устройства вообще не позволяют разблокировать загрузчик, не говоря уже о добавлении [собственного корня доверия](#кастомные-avb-ключи). Это один из способов, которыми компании ограничивают выбор пользователей и открытые платформы; сама Google нацелилась на установку «несанкционированного» ПО своей [программой проверки разработчиков Android](https://developer.android.com/developer-verification).

В этом списке собрана информация о том, как компании относятся к разблокировке устройств, которые они продают, и о возможных способах обхода блокировок. Список в основном посвящён Android, но содержит сведения и о других устройствах. Если вы знаете конкретные подробности или методы разблокировки, создайте PR или напишите в [обсуждениях](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/discussions).

# Список:

> [!CAUTION]
> Не забывайте, что какой бы милой компания ни была, <br/>
> вы не должны доверять ей, <br/>
> если процесс разблокировки нельзя провести на 100% в режиме офлайн!

## ⛔ Избегать любой ценой!

Следующие производители сделали невозможной разблокировку загрузчика своих устройств без использования обходных путей.

### [Alcatel](brands/alcatel/README.md)

### [Amazon](brands/amazon/README.md)

### [Apple](brands/apple/README.md)

### [Asus](brands/asus/README.md)

### [Cat](brands/cat/README.md)

### [Coolpad](brands/coolpad/README.md)

### [Doogee](brands/doogee/README.md)

### [Energizer](brands/energizer/README.md)

### [Huawei](brands/huawei/README.md)

### [Infinix](brands/infinix/README.md)

### [Meizu](brands/meizu/README.md)

### [Panasonic](brands/panasonic/README.md)

### [Samsung](brands/samsung/README.md)

### [Sharp](brands/sharp/README.md)

### [TCL/BlackBerry](brands/tcl/README.md)

### [Vivo/IQOO](brands/vivo/README.md)

### [Vsmart](brands/Vsmart/README.md)

### [Windows phones](brands/winphones/README.md)

### Заблокированные под оператора устройства

> [!NOTE]
> Телефонные бренды по-разному обрабатывают блокировку оператора, поэтому проверьте руководство по устройству или обратитесь в службу поддержки.

Заблокированные под оператора устройства — это те, которые вы получаете после заключения контракта с оператором связи. Это довольно распространено в Северной Америке и (якобы) позволяет сэкономить на устройстве.

Как правило, почти все заблокированные под оператора устройства не позволяют разблокировать загрузчик. Обычно это оправдано, так как разблокировка позволила бы полностью обойти контракт. Проблема в том, что многие устройства по-прежнему не позволяют разблокировать загрузчик даже после снятия блокировки оператора. Подробнее см. на [странице операторов](../carriers/README.md).

## 🍅 Просто ужасно!

Следующие производители допускают разблокировку только при определённых условиях, таких как регион, модель, SOC и т.д., или требуют жертву для разблокировки.

### [Hisense](brands/hisense/README.md)

### [HMD/Nokia](brands/nokia/README.md)

### [Honor](brands/honor/README.md)

### [HTC](brands/htc/README.md)

### [LG](brands/lg/README.md)

### [Motorola/Lenovo/NEC](brands/motorola/README.md)

### [OPPO/Realme](brands/oppo/README.md)

### [Oukitel](brands/oukitel/README.md)

### [Xiaomi/Redmi/POCO](brands/xiaomi/README.md)

### [ZTE/nubia/Redmagic](brands/zte/README.md)

## ⚠️ Действуйте осторожно!

Следующие производители требуют подключения к интернету и/или периода ожидания перед разблокировкой.

### [Fairphone](brands/fairphone/README.md)

### [Google/Nexus](brands/google/README.md)

### [itel](brands/itel/README.md)

### [OnePlus](brands/oneplus/README.md)

### [Sony](brands/sony/README.md)

### [Tecno](brands/tecno/README.md)

## ℹ️ «Пока безопасно» :trollface: 

### [Blackview](brands/blackview/README.md)

### [Cubot](brands/cubot/README.md)

### [Micromax](brands/micromax/README.md)

### [Microsoft](brands/microsoft/README.md)

### [Nothing](brands/nothing/README.md)

### [Shift](brands/shift/README.md)

### [Teclast](brands/teclast/README.md)

### [Teracube](brands/teracube/README.md)

### [TP-Link/Neffos](brands/tplink/README.md)

### [Ulefone](brands/ulefone/README.md)

### [Umidigi](brands/umidigi/README.md)

### [Volla](brands/volla/README.md)

# Прочая информация

## Кастомные AVB ключи

Кастомные ключи Android Verified Boot, или [настраиваемый пользователем корень доверия](https://source.android.com/docs/security/features/verifiedboot/device-state#user-settable-root-of-trust), — дополнительная функция AVB, позволяющая запускать пользовательскую ОС с заблокированным загрузчиком.

Редко можно встретить устройство, поддерживающее кастомные ключи AVB, но некоторые устройства можно найти [здесь](https://github.com/chenxiaolong/avbroot/issues/299).

## Универсальные SOC-методы

Сначала проверьте страницу производителя: там могут быть исключения.

### Kirin
Kirin 620, 650, 655, 658, 659, 925, 935, 950, 960:<br/>
Возможно разблокировать, используя тестпоинты и [PotatoNV](https://github.com/mashed-potatoes/PotatoNV) (прочтите README).

### MediaTek
Если ваше устройство MediaTek уязвимо к [mtkclient](https://github.com/bkerler/mtkclient) ([форк старой версии](https://github.com/R0rt1z2/mtkclient)) или [Penumbra](https://github.com/shomykohai/penumbra), с их помощью можно разблокировать загрузчик.<br/>
Патчи загрузчика (LK) можно применить с помощью [lkpatcher](https://github.com/R0rt1z2/lkpatcher) ([веб-версия](https://lkpatcher.r0rt1z2.com/)), а для плат ARMv7 — [kaeru](https://github.com/R0rt1z2/kaeru/wiki). Для загрузки с пропатченным LK требуется уже разблокированный загрузчик, либо такая загрузка может быть вовсе не поддерживаться.

### Qualcomm 

#### Snapdragon 8 Elite Gen 5 / Snapdragon 8 Elite

**Исправлено в феврале-марте 2026**

На чипах Snapdragon 8E5/8E Qualcomm представила [уязвимость (CN)](https://www.cnblogs.com/sakrain/p/-/unlock-your-qualcomm) ([POC](https://github.com/kasnria001/qualcomm_gbl_exploit_poc)), при которой процесс загрузки не выполнял проверку подписи для Generic Bootloader, поэтому при наличии доступа на запись к разделу `efisp` было возможно выполнение произвольного кода.

Хотя сама уязвимость является универсальной для платформы, для получения root-доступа и записи GBL требуются устройство-/OEM-специфические трюки. Некоторые из них существуют для [устройств Xiaomi](brands/xiaomi/README.md#snapdragon-8-elite8gen38gen28gen1).

> [!NOTE]
> Лежащее в основе внедрение команд в командную строку fastboot через Qualcomm ABL (`fastboot oem set-gpu-preemption` / `set-hw-fence-value` для загрузки с `androidboot.selinux=permissive`; см. [QualcommPermissive](https://github.com/NotAndrej/QualcommPermissive) и [qualcomm-gbl-exploit-checker](https://github.com/chkndrp/qualcomm-gbl-exploit-checker)) также затрагивает другие устройства Qualcomm. Источники на CoolAPK и [rootWithoutUnlockBootloaderList](https://github.com/lokey0905/rootWithoutUnlockBootloaderList/blob/main/README.en.md) показывают, что после перевода SELinux в permissive временный root может заработать и на телефонах не от Xiaomi при связке с другими методами повышения привилегий (такими как [Magica](https://github.com/vvb2060/Magica) через изолированные службы или другие OEM-специфичные службы).

#### Другие

Общий эксплойт:<br/>
[alephsecurity.com](https://alephsecurity.com/2018/01/22/qualcomm-edl-2/) — секция разблокировки загрузчика.

### Unisoc
Если у вас телефон с чипсетами Unisoc UMS9620 или старше, вы можете использовать [эту уязвимость](https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader) (для UMS9621 требуется [это](https://github.com/TomKing062/exec_addr_v2) в качестве адреса выполнения) для получения временного обхода защищённой загрузки и постоянной разблокировки загрузчика. Это работает на всех устройствах, кроме некоторых с [модифицированным uboot](https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/wiki/patch_do_cboot%E2%80%90SPL#part-2-modify-fdl2ubootlk), которые требуют [этот](https://github.com/TomKing062/unisoc_chipram_signcheck_exploit), [этот](https://github.com/YC-nw/bsp_sign_fxxker) или [этот](https://github.com/kasnria001/unisoc_secure_boot_bypass) эксплойт. Все три последних ссылки используют один и тот же метод, но реализованы разными людьми с возможными различиями. Кроме того, помимо разблокировки загрузчика, с помощью этого метода можно полностью отключить dm-verity, пропатчив раздел trustos, что позволит загружать неподписанные разделы.

Для телефонов с Unisoc UMS312, UMS512 или UD710 вы можете использовать [этот](https://github.com/TomKing062/CVE-2022-38691_38692) эксплойт для получения постоянного обхода защищённой загрузки, что означает, что все прошивки, включая splloader и uboot, могут быть модифицированы и переподписаны.

Также вы можете обратить внимание на: [Spectrum_UnlockBL_Tool](https://github.com/zhuofan-16/Spectrum_UnlockBL_Tool), [xdaforums.com](https://xdaforums.com/t/alldocube-t803-smile_1-bootloader-unlock-w-unisoc-t310.4393389/) или [subut](https://unisoc-android.github.io/subut/).

***
