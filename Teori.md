## SSD Detector
* Bu çalışmada MobilNet mimarisi ile SSD (Single Shot Detector) kullanılmıştır. Genel olarak görüntüdeki herhangi birşey yakalamak için yalnızca tek bir çekim yeterli olmaktadır.
* R-CNN gibi diğer detectorlerler ile kıyaslandığında SSD oldukça hızlıdır.
* MobileNet isminden de anlaşılacağı üzere kaynakların kısıtlı olduğu cihazlar için tasarlanmış DNN(Deep Neural Network)'lerdir. Örneğin mobil cihazlar, IP kameralar, tarayıcılar vb.
* Bu sebeple MobileNet SSD teorik olarak daha hızlı olduğundan tercih edilmiştir.

## Centroid Tracker(Merkez Takipcisi)
* Bu uygulamada kullanılan centroid tracker en güvenilir trackerlerden birisidir.
* Mantığını basitce anlatmak gerekirse nesnelerin cevrelerine atanan kutuların merkezini hesaplar. Yani bu kutular(bounding box) nesnelerin resim üzerindeki (x,y) koordinatlarına karşılık gelmektedir.
* Bu koordinatlar SSD tarafından belirlendiğinde Centroid tracker koordinatları SSD tarafından verilen kutunun ağırlık merkezini hesaplar.
* Ardından resim framelerini takip edebilmek için belirlenen her nesneye bir ID atanır ve takip edilir. Bu sayede belirli alana girdiği ya da çıktığı belirlenebilir.


![Ekran Alıntısı](https://user-images.githubusercontent.com/7438538/173177010-73525774-cb5d-442b-87f5-bc8f9bcfeccd.PNG)

