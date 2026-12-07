# Форматы контента HoloCubic (сверено с прошивкой и эталонами SD_Card)

## image/<name>.bin
LVGL v8 binary image, cf = LV_IMG_CF_TRUE_COLOR_ALPHA (5):
- заголовок 4 байта, little-endian uint32: cf | (w << 10) | (h << 21);
  для 240x240 это 0x1E03C005 -> байты 05 C0 03 1E (совпадает с эталоном butterfly_1.bin);
- далее на пиксель 3 байта: [RGB565 lo, RGB565 hi, alpha=0xFF];
- размер 240x240: 4 + 57600*3 = 172804 байта (эталон 172805 = +1 служебный хвост, не влияет).
Чтение в прошивке: picture.cpp -> display_photo() -> lv_img_set_src("S:...").

## image/<name>.jpg
Прямой путь: picture.cpp вызывает TJpgDec.drawSdJpg; picture_init делает tft->setSwapBytes(true).
Гарантированный fallback, если бинарный путь капризничает на конкретной сборке LVGL.

## movie/<name>.rgb
Покадровый raw RGB565 LITTLE-endian, без заголовка и без выравнивания.
RgbPlayDecoder читает полосами MOVIE_BUFFER_SIZE = 28800 байт (240x60x2) и отдаёт
pushImageDMA((uint16_t*)buf) при swap=false -> порядок байт в файле LE.
Кадр = 115200 байт; fps задаётся конвертером при ресэмпле таймлайна GIF.

## movie/<name>.mjpeg
Конкатенация JPEG-кадров (SOI..EOI); MjpegPlayDecoder ищет маркер FFD9.
Конвертер пока не пишет mjpeg — используй .rgb или готовые .mjpeg с карты.