# Konsol balkon hesaplayıcı

Konsol (balkon) için tarayıcıda çalışan ön hesap aracı. Taşıyıcı sistemi ve kesiti seçersin, balkonun boyutlarını ve yüklerini girersin; site eğilme, kesme, sehim, çatlak, yangın, titreşim ve bağlantı kontrollerini canlı yapar.

**Canlı site:** https://x-r1.github.io/konsol-balkon-hesaplayici/

## Sistemler

- Betonarme konsol döşeme (ucu inceltilmiş seçeneğiyle)
- Betonarme konsol kiriş
- Çelik I profil (IPE / HEB)
- Çelik kutu profil
- Kompozit (HEA 200 + beton, yaklaşık)
- Lamine ahşap (GL24h–GL32h)

## Sekmeler

- **Konsol:** yükler (TS 498), tekil veya bölgesel yayılı ek yük, korkuluk itmesi, TBDY düşey deprem, eğilme, kesme, yanal burkulma, uzun vadeli sehim, çatlak genişliği, yangın, titreşim, akma–esneme–kopma.
- **Bağlantı:** donatı kenetlenmesi ve bindirme (TS 500), alın levhalı bulonlu bağlantı ve ankraj plakası (EC3-1-8, TS EN 1992-4), ahşapta bulonlu bağlantı (EC5), kolon ve kenar kirişi kontrolleri, bağlantının dönme rijitliği.
- **Karşılaştırma:** kaydedilen senaryoları yan yana karşılaştırır.
- **Hesap raporu:** girdiler, yükler, kontroller, çizimler ve yöntem.

## Kullanılan yönetmelikler

TS 498, TS 500, TBDY 2018, TS EN 1992-1-1 / 1992-1-2 / 1992-4, TS EN 1993-1-1 / 1993-1-2 / 1993-1-8, TS EN 1995-1-1 / 1995-1-2 (bazıları basitleştirilmiş).

## Uyarı

Bu araç ön boyutlandırma ve öğrenme içindir. Profil değerleri standart tablolardan alınmıştır; kompozit kesit, yangın ve bazı bağlantı hesapları yaklaşıktır. Uygulama projesinin ve yetkili inşaat mühendisinin hesabının yerini tutmaz.

## Not

GitHub Pages üzerinde senaryolar tarayıcıya (localStorage) kaydedilir. Hesap raporu HTML olarak indirilebilir; tarayıcıda açıp Yazdır → PDF ile PDF alınabilir.
