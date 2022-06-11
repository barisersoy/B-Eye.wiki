# Programın Çalıştırılması

**`python3 Run_m.py --prototxt mobilenet_ssd/MobileNetSSD_deploy.prototxt --model mobilenet_ssd/MobileNetSSD_deploy.caffemodel --input videos/example_01.mp4 `**


![68747470733a2f2f696d6775722e636f6d2f536146316b6b332e67696622](https://user-images.githubusercontent.com/7438538/173186710-821e8726-e910-4fb1-872e-d42abbb024b0.gif)



Burada sistemi bir mp4 video dosyası üzerinden nasıl çalıştırılabileceği gösterilmiştir. --prototxt ile mobileNetSSD prototxt dosyası --model ile caffemodel dosyasının adresleri gösterilmiştir. --input ile ise video dosyasının path'i verilmiştir. Eğer url ile bir kamera ile çalışılacaksa bu kısıma gerek kalmamaktadır.


***


Projenin çalıştırılması için gerekli konfigürasyon bilgileri **mylib** klasörü altında **config.py** içerisinde tutulmaktadır. Öncelikle bu dosya içerisindeki parametreleri açıklayarak başlayabiliriz;

![2022-06-11_13-46](https://user-images.githubusercontent.com/7438538/173184592-bb4468ae-e7d9-4905-b410-4d7d921c9768.png)

## Mail Özelliği
Öncelikle sisteme bir mobilite katan mail özelliğinden başlayacak olursak yukarıda görülen parametreler uygun şekilde ayarlandığında mylib klasörü altında mailer.py yardımı ile sistem mail ile kullanıcıyı bilgilendirmektedir. Öncelikle bu özelliği aktif edebilmek için **ALERT** parametresi **True** olacak şekilde ayarlanmalıdır. Burada **Threshold** değeri içeride insan sayısı kaçı geçtiğinde bilgilendirme yapılması istenen değerdir. Örneğin 2 ayarlandığında içerideki kişi sayısı 2'yi geçecek olursa **MAIL** parametesi içerisine yazılan mail adresine bildirim yapılmaktadır. Ancak **mailer.py** içerisinde de ayarlamalar yapmamız gerekmektedir.

![2022-06-11_13-58](https://user-images.githubusercontent.com/7438538/173185201-c2852a95-f4e0-4605-8522-fc2bd1fd0aa8.png)

Burada mailin hangi mail adresi üzerinden gönderileceği ve şifresi girilmelidir. Dikkat edilmesi gereken husus GMail hesabı üzerinden **2 Adımlı doğrulama ve düşük güvenlikli uygulamara izin verilmesidir**.

## IP Kamera ya da Video Seçeneği

Konfigürasyon dosyasında url yazan kısma kameranın ip adresi yazılır ise o kameraya bağlanarak sistem bu kamera için çalışmaktadır. IP kamera değil USB kamera ise `lsusb` komutu ile webcam arayüzü tespit edilip **/dev/video0** gibi etiketi url alanına yazılmalıdır.

## Zamanlama Seçeneği

Projeye Schedule kütüphanesi eklendiği için sistem üzerinden belirli zamanlama ayarları yapılabilmektedir. Run_m.py kod dosyasının en sonunda bulunan alana istenildiği şekilde ayarlama seçenekleri konfigürasyon dosyasındaki **Scheduler=True** yapıldıktan sonra eklenebilmektedir.

![2022-06-11_14-12](https://user-images.githubusercontent.com/7438538/173185505-4fe7e826-0e84-4e01-a0b3-f0ff57d360fc.png)

Örneğin yukarıdaki durumda sistem her gün sabah saat 9'da çalışmaya başlayacaktır.

