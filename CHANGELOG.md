# Changelog

<!--
Telegram: end each version's section with a hidden block for the StillCraft chat. Start it with a
line "<!-- tg", then 2-4 short lines in Russian for users (what is new, what is fixed), no markdown,
then close it like any HTML comment. The release notes carry it, and the chat bot posts those lines.
-->

## [1.3.4] - 2026-12-22

### Changed
- **The act is signed without scrolling (#11).** The signature line and the «Sign» button stay at the bottom of the screen however many things are in the act; the photos scroll above them.

<!-- tg
В «Кураторе» кнопка «Подписать» теперь всегда внизу экрана.
Больше не нужно листать весь акт до конца, сколько бы снимков в нём ни было.
-->

## [1.3.3] - 2026-12-16

### Fixed
- **Videos fill the screen (#10).** The player fits a video to the screen keeping its proportions; a small or vertical clip no longer plays as a little box in the middle of black.

### Changed
- The demo carries a short clip of its own, so its videos really open in the player.

<!-- tg
В «Кураторе» видео теперь открывается на весь экран с сохранением пропорций – маленький или вертикальный ролик больше не играет крошечным окошком посреди чёрного фона.
-->

## [1.3.2] - 2026-12-02

### Added
- **The best of a series is marked right there (#9).** Each of the similar shots has a star: it makes the shot the best and keeps it, so it no longer has to be opened again after the crate to get its star. The full-screen view has the star next to «Keep this one», and the ★ button under the card stars the shots already marked. The best go to the main hall, the other marked stay, the rest go into the act.

<!-- tg
В похожих кадрах теперь можно сразу отметить лучшее: на каждой миниатюре есть звёздочка, и в просмотре на весь экран тоже
Отмеченный звёздочкой кадр остаётся и попадает в главный зал, возвращаться к нему после разбора больше не нужно
-->

## [1.3.1] - 2026-11-26

### Changed
- **Several shots of a series can stay (#8).** Similar frames are now marked rather than picked: tap as many as you want to keep, and the button says how many – «Keep 2». The rest go into the act as before. In the full-screen view the button marks and unmarks the shot without closing, so you can go through the whole series there.

<!-- tg
В похожих кадрах теперь можно оставить несколько: отметьте нужные, и кнопка покажет, сколько останется, – например, «Оставить 2»
Остальные уйдут в акт, как и раньше. Отмечать можно и в просмотре на весь экран
-->

## [1.3.0] - 2026-11-26

### Added
- **A closer look at similar shots (#7).** In a series of near-identical frames, the lens on a shot (or a long press) opens it over the whole screen: swipe between the frames, pinch or double-tap to zoom in, and make the one you like the original from there. Each frame shows its time to the second and its size, so the shots of one burst can be told apart.

<!-- tg
Похожие кадры теперь можно рассмотреть: нажмите на лупу на миниатюре или подержите палец
Кадры листаются на весь экран, приближаются двумя пальцами или двойным нажатием, а подлинник выбирается прямо оттуда
-->

## [1.2.1] - 2026-11-22

### Fixed
- **What was kept can be seen, and doesn't come round again (#5).** A month gone through opened straight into a second look, so the same photos showed up once more and seemed doubled. Now it opens what was kept that month – the photos are in the gallery in their places, not copies – and the second look is a button there. «Kept» on the front page opens everything kept, «best» the main hall.

<!-- tg
Разобранный месяц теперь показывает всё, что вы в нём оставили, – фото лежат в галерее на своих местах, это не копии
Второй обход по оставленному запускается отдельной кнопкой, а не нажатием на месяц, поэтому одни и те же фото больше не попадаются снова
Счётчик «оставлено» на главном экране открывает всё оставленное
-->

## [1.2.0] - 2026-11-20

### Added
- **A guest book (#6).** Visitors come to the museum, more with every exhibit and hall, and the front page says how many came today. After each crate gone through, and once a day, one of them writes a line about what is there now: a hall by its name, the week's exhibition, the month just sorted, the new wing.
- **Captions (#4).** A kept photo can be captioned in its hall, «New Year 2019. Mum and me»; the caption shows under the photo.
- **A frame on the home screen (#4).** A widget with a photo from the museum and its caption: every exhibit, everything kept, one hall, or this day in other years. It changes once a day and on a tap.
- Release builds now carry an AAB for Google Play.

<!-- tg
В музее появилась книга отзывов: посетители приходят и пишут о ваших залах и выставках, а после каждого разобранного ящика – о новых поступлениях.
К фотографиям можно добавлять подписи, например «Новый год 2019. Мама и я».
Новый виджет «Рамка» показывает на главном экране фото из музея с подписью и меняет его раз в день или по нажатию.
-->

## [1.1.1] - 2026-11-13

- Photos are sharp again (#3). A full card in the crate or the hall now decodes the original photo, scaled down to the screen, instead of the system thumbnail that stops at about 512 px; grid tiles ask for a picture as big as the tile really is on screen.

<!-- tg
Исправлено: фотографии больше не смазанные. Карточка в ящике и в зале берёт оригинал снимка, а плитки – картинку под свой настоящий размер.
-->

## [1.1.0] - 2026-11-08

### Added
- A crate gone through can be looked at again: «look again» on a finished month opens what was kept there, to sort once more (#1).
- «Write them all off» for a series of near-identical shots, with a second tap, since none will be left (#1).

### Fixed
- Signing an act sometimes counted nothing: if Android rebuilt the screen behind the delete dialog, the files went but the freed space and the museum's growth stayed where they were (#2). Now it is counted by what the gallery really lost, even after the app was closed. A file the gallery gives no size for gets it from the file itself.
- The crate's summary says the space is freed once the act is signed.

<!-- tg
Исправлено: после подписи акта освобождённое место иногда не засчитывалось – теперь считается всегда.
Новое: разобранный месяц можно «пересмотреть» и разобрать оставленное ещё раз, а серию похожих кадров – «списать все».
-->

## [1.0.4] - 2026-11-01

### Changed
- Write off is now a swipe left, «later» a swipe up.
- The museum door is drawn in lines like the rest of the front, not filled orange, and fills the middle bay: the column that ended in a stub over it is gone.

### Fixed
- The stamps were still cut at the corners while they faded in.
- After a card flies off, the next one rises smoothly instead of jumping into place, and the card under it no longer shows up empty for a moment.

<!-- tg
Списать — теперь свайп влево, отложить — вверх.
Карточки сменяются плавнее, штампы больше не обрезаны.
Дверь музея больше не оранжевая.
-->

## [1.0.3] - 2026-11-01

### Changed
- A video plays right in the app instead of opening another app.
- «Экспонат» is now «лучшее» (and «exhibit» is now «best»): the hold gesture, the ★ button, its stamp and the counts.

### Fixed
- The swipe stamps («ОСТАВЛЕНО», «СПИСАНО»…) were cut at the corners.

<!-- tg
Видео теперь играет прямо в Кураторе, без перехода в другое приложение.
Штампы на карточках больше не обрезаны по краям.
Вместо непонятного «экспонат» теперь «лучшее».
-->

## [1.0.2] - 2026-11-01

### Changed
- The last onboarding button says «Открыть Куратор».

<!-- tg skip -->

## [1.0.1] - 2026-11-01

### Fixed
- A card could keep showing the previous photo when the next one took its place (the training crate showed the same shot in every lesson).

<!-- tg skip -->

## [1.0.0] - 2026-11-01

### Added
- Crates by month and special collections (screenshots, videos, chats, heavy files).
- The expert: blurred, dark, screenshots and duplicates put aside on the phone; series of near-identical shots as one card.
- Swipes and buttons: write off, keep, put into an album, put aside, hold for an exhibit; undo.
- The act of write-off with one system dialog for the whole act.
- Halls as albums, with a move into a real `Pictures/<hall>` folder.
- Light and dark themes; a training crate that teaches every gesture before the gallery is opened.
- Wings that open with the freed space, ranks, the exhibition of the week with a poster to send, "from the storeroom", the chronicle.
- An optional morning note. English and Russian.

<!-- tg
Куратор — разбор галереи как работа хранителя музея: ящики по месяцам, по одному жесту на фото.
Эксперт заранее откладывает смазанное, скриншоты и дубли, серии похожих кадров приходят одной карточкой.
Ничего не удаляется, пока вы не подпишете акт, а освобождённое место достраивает музей — крыло за крылом.
Светлая и тёмная темы, обучение на учебном ящике, без интернета.
-->
