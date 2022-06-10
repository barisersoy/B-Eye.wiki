## SSD Detector
* Bu çalışmada MobilNet mimarisi ile SSD (Single Shot Detector) kullanılmıştır. Genel olarak görüntüdeki herhangi birşey yakalamak için yalnızca tek bir çekim yeterli olmaktadır.
* R-CNN gibi diğer detectorlerler ile kıyaslandığında SSD oldukça hızlıdır.
* MobileNet isminden de anlaşılacağı üzere kaynakların kısıtlı olduğu cihazlar için tasarlanmış DNN(Deep Neural Network)'lerdir. Örneğin mobil cihazlar, IP kameralar, tarayıcılar vb.
* Bu sebeple MobileNet SSD teorik olarak daha hızlı olduğundan tercih edilmiştir.

## Centroid Tracker(Merkez Takipcisi)
* Bu uygulamada kullanılan centroid tracker en güvenilir trackerlerden birisidir.
* Mantığını basitce anlatmak gerekirse nesnelerin ce