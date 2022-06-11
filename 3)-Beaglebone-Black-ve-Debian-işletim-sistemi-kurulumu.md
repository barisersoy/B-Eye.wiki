# BeagleBone Black

Bu çalışmada donanım olarak BeagleBone Black tercih edilmiştir. Single on board ailesinin bir üyesi olan BeagleBone Black kredi kartı boyutlarında olan ve hızla büyüyen topluluğu sayesinde yeterince geliştirme desteği alabileceğiniz bir geliştirme platformudur. BeagleBone Black, on-board micro-HDMI portu, 512 MB DDR3L DRAM'i, 4GB on-board flash belleği Texas Intruments firmasının gömülü sistem tasarımı ve yüksek işlem kapasitesi gerektiren uygulamalara uygun Sitara serisinden AM3358 1GHz 2000MIPS (ARM-Cortex-A8) işlemcisi ve opsiyonel JTAG'ı ile göze çarpan bir geliştirme kartıdır. Fiziksel hesaplama ve küçük gömülü bir sistem olarak tasarlanmak istenen projelerde oldukça uygun bir seçimdir.

![2022-06-11_12-00](https://user-images.githubusercontent.com/7438538/173181252-71a804c8-3ff3-4a9e-b1a6-efa6a8f4db0c.png)
 
# Debian İşletim Sistemi Kurulumu
* Kullanım amacına uygun olan işletim sistemi dosyası [Beagleboard Images](https://beagleboard.org/latest-images) resmi sitesi üzerinden indirilir.
* Win32 Disk Imager programı indirilerek ya da Linux bilgisayarda terminal üzerinden bootable SD kart oluşturulur.

**NOT1:** Imaj dosyalarında **eMMC** ibaresinin bulunup bulunmadığına dikkat edilmelidir. Bunun anlamı BeagleBone Black işletim sistemini SD kart üzerinden mi boot edecek yoksa üzerinde bulunan birime yükleme yaparak oradan mı boot edilecek. eMMC ifadesi bulunan imaj dosyaları eMMC üzerinden boot edilir. SD kart takıldıktan sonra BOOT tuşuna basılarak sisteme güç verilirse eMMC SD kart yüklemesi gerçekleşecektir. Bu projede SD kart üzerinden boot edildiğinden eMMC ifadesi olmayan imaj tercih edilmiştir.

**NOT2:** Bazı imaj dosyaları amacına uygun olduğundan dolayı grafiksel arayüzler barındırmazlar. Bu işletim sistemleri yalnızca terminal ekranı olarak açılacaktır. Dilenirse sonradan LXQT gibi arayüzler yüklenebilir fakat imaj dosyasını GUI destekli seçmek daha kolay olacaktır.



![asd](https://user-images.githubusercontent.com/7438538/173181894-28044ebc-1b4f-4be0-834b-288e1f27c587.png)

