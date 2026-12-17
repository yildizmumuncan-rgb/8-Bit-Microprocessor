# 8-Bit Mikroişlemci (Logisim CPU Tasarımı)

Bu repo, **Logisim (v2.7.1)** üzerinde tasarlanmış 8-bit dijital mikroişlemci devresini ve bellek/decoder içerik dosyalarını içerir.

## Genel CPU Görünümü

![CPU Genel Görünüm](%C4%B0mages/CPU.png)

## Bileşenler ve Ne İşe Yararlar?

* **CPU:** Internal/External Address & Data Bus, Program Counter, Instruction Register, RAM, Step Counter, 7-Segment Display ve LED göstergeleriyle tüm alt birimleri bir araya getiren ana devredir.
* **MEMORY CELL:** `CLOCK`, `WE`, `DİN`, `OE`, `RESET`, `DOUT` ve `STORED DATA` sinyalleriyle çalışan temel tek bitlik saklama hücresidir.
* **REGİSTER:** Bellek hücrelerinden oluşturulan 8-bit saklayıcı modülüdür; devrede Register A, Register B, Output Register ve MBR gibi yapılarda veri tutmak için kullanılır.
* **MAR (Memory Address Register):** Bellek işlemlerinde kullanılacak 4-bit adresi tutan saklayıcıdır.
* **ALU (Arithmetic Logic Unit):** `REG A` ve `REG B` girişlerinden aldığı 8-bit veriler üzerinde toplama işlemi yapıp sonucu (`ALU RESULT`, `DOUT`) ve elde bilgisini (`CARRY OUT`) üreten aritmetik birimdir.
* **DECİMAL DECODER:** Giriş verisine karşılık ROM tablosundan okuma yaparak 32-bit çıkış üreten kod çözücü modülüdür.
* **CU I & CU II (Control Unit):** Opcode (`OPC0–OPC3`) ve adım sayacı (`SC0–SC2`) girişlerine göre devredeki `C0–C15` kontrol sinyallerini üreten kontrol birimleridir.

## Kurulum ve Dosya Kullanımı

Bu projede harici bir kurulum adımı yoktur; yalnızca **Logisim (v2.7.1 veya uyumlu bir sürüm)** kullanmanız yeterlidir.

1. Logisim'i açın ve [`MİKROİŞLEMCİ.circ`](MİKROİŞLEMCİ.circ) devre dosyasını yükleyin.
2. Bellek ve kod çözücü dosyaları şu bileşenlerle ilişkilidir:
   * [`Decimal Decoder File`](Decimal%20Decoder%20File): [`MİKROİŞLEMCİ.circ`](MİKROİŞLEMCİ.circ) içindeki **`DECİMAL DECODER`** alt devresinde bulunan **`ROM`** bileşeninin (`addr/data: 8 32`) `v2.0 raw` içeriğidir.
   * [`RAM FİLE`](RAM%20F%C4%B0LE): [`MİKROİŞLEMCİ.circ`](MİKROİŞLEMCİ.circ) içindeki **`CPU`** ana devresinde yer alan **`RAM`** bileşenine (`addrWidth: 4`, `bus: separate`) sağ tıklayıp *Load Image...* üzerinden yükleyebileceğiniz `v2.0 raw` bellek/test verisidir.
3. Devre üzerindeki `CLOCK` ve kontrol girişleriyle simülasyonu adım adım çalıştırabilirsiniz.

## Kaynaklar / Referans Oynatma Listesi

* **Designing 8 bit Computer using Logisim** — *Dawit Kefyalew* (12 videoluk YouTube oynatma listesi): https://youtube.com/playlist?list=PL26O2JyrmxV7CWzV9hCCJWMyiOlVMIF8z&si=PNgO1imH9s4lfroP
