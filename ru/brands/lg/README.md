# LG

- Вердикт: **🍅 Просто ужасно!** (снят с производства)
- Вердикт: **⛔ Избегать любой ценой!** (Unisoc)
- Вердикт (часы): **ℹ️ «Пока безопасно» :trollface:**

Раньше у LG был портал для разработчиков, где можно было разблокировать телефоны, но он поддерживал только **некоторые** международные модели. В декабре 2021 LG [объявила][announcement-archive] о закрытии портала из-за прекращения производства телефонов. Устройства на Unisoc никогда официально не были разблокируемы — это *не* вина LG, Unisoc официально не поддерживает разблокировку.

На некоторых моделях (таких как Stylo 3 Plus и G6) загрузчик всё ещё можно официально разблокировать через `fastboot oem unlock`, **только если [телефон от T-Mobile][t-mobile-unlock]**. Версии T-Mobile также имеют удалённые большинство команд fastboot, включая `fastboot flash`, `erase` и `boot`, начиная с [LG V10 на Android 6][TMO Fastboot commands removed]. Кроме того, на некоторых [не-T-Mobile устройствах LG][Fastboot commands removed INT] [(пример 2)][USC Fastboot commands removed] также удалены `fastboot boot`, `flash` и/или `erase`.

Старые устройства (до 2015) либо вообще не имеют проверки разделов (на версиях ОС, выпущенных до 2015), либо могут быть разблокированы через [`adb reboot oem-unlock`](https://xdaforums.com/t/official-bootloader-unlock-procedure-from-lg-and-the-one-that-works-for-everyone.2224020/) (некоторые устройства до 2013), и при наличии root-эксплойта (на устройствах без проверки разделов) можно просто прошить модифицированные разделы через dd, как рекомендуется в некоторых официальных [инструкциях][install guides] LineageOS. На более старых версиях Android также можно использовать [lglaf](https://github.com/Lekensteyn/lglaf).

Новые бюджетные телефоны LG (2018+), включая устройства серий K и Stylo, обычно не имеют видимого Fastboot по умолчанию.

На большинстве устройств LG со скрытым fastboot к нему можно получить доступ, стерев LG Download mode (также известный как LAF). Обычно он стирается либо через root (устройства до 2015), либо через EDL (устройства с 2015*).

Большинство устройств LG под оператора (кроме устройств T-Mobile, выпущенных до 2018) также обычно имеют скрытый Fastboot по умолчанию.

## Часы
Все часы LG на Android Wear/Wear OS используют [стандартную процедуру разблокировки](../../misc/generic-unlock.md) через fastboot.

## Неофициальные методы
Помимо общих неофициальных методов для устройств на MediaTek, Unisoc и Devinfo (для некоторых Qualcomm SoC), на некоторых устройствах с Qualcomm SoC доступны утёкшие [инженерные загрузчики][SDM845 ENG Boot], например для LG G7.

Также существуют эксплойты загрузчика, такие как [CVE-2020-12753] ([PoC]) ([Рабочий пример]) и [этот][LG V30 bootloader unlock exploit], которые позволяют разблокировать загрузчик.

Большинство телефонов LG на Qualcomm Snapdragon 410, например LG Spirit, G4c и K10, не проверяют подпись aboot, что позволяет пропатчить его для обхода проверки подписи образов и фактически разблокировать загрузчик, подобно некоторым старым [инженерным загрузчикам](https://xdaforums.com/t/guide-lg-g6-bootloader-unlock-2025.4772845/) LG. Некоторые примеры можно [найти](https://xdaforums.com/t/bootloader-unlock-for-all-lg-spirit-phones.3673974) [здесь](https://xdaforums.com/t/fixed-guide-bootloader-unlocked-lg-g4c-bootloader-is-unlocked.3637105) [и здесь](https://xdaforums.com/t/guide-bootloader-unlocked-qualcomm-bootloader-is-unlocked.3558810).


***
Автор: [Ivy / Lost-Entrepreneur439](https://github.com/Lost-Entrepreneur439), [DiabloSat](https://github.com/progzone122), [TheEnby](https://github.com/TheEnby)<br/>

Информация о Qualcomm Snapdragon 410 добавлена [Eggmanplant](https://github.com/Eggmanplant)<br/>

[announcement-archive]:https://www.reddit.com/r/LineageOS/comments/r961u3/termination_of_lg_mobile_developer_website/
[t-mobile-unlock]:https://xdaforums.com/t/unlock-bootloader-tmo.3578099/
[install guides]:https://wiki.lineageos.org/devices/d852/install/#installing-a-custom-recovery-using-dd

[CVE-2020-12753]:https://douevenknow.us/post/619763074822520832/an-el1el3-coldboot-vulnerability?

[PoC]:https://github.com/shinyquagsire23/CVE-2020-12753-PoC

[TMO Fastboot commands removed]:https://xdaforums.com/t/v10-bootloop-fix-lengthens-life.3694064/post-74461372

[USC Fastboot commands removed]:https://xdaforums.com/t/lg-v30-v30-v30s-bootloader-unlock-root-method-with-clear-instructions.3790500/post-76573357

[Fastboot commands removed INT]:https://xdaforums.com/t/recovery-official-f500-ls991-h81x-us991-vs986-a7-a9-twrp-2020-06-22.3442424/post-73830593

[Рабочий пример]:https://xdaforums.com/t/rle888-bootloader-unlock-exploit-for-the-lg-g5.4792237/

[LG V30 bootloader unlock exploit]:https://xdaforums.com/t/lg-v30-v30-v30s-bootloader-unlock-root-method-with-clear-instructions.3790500/

[SDM845 ENG Boot]:https://xdaforums.com/t/guide-guide-to-unlock-bootloader-for-every-lg-sdm845-except-g710tm-with-photos.4168771/
