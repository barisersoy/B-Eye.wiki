**Kütüphane yüklemelerinden önce sistemin güncel hale getirilmesinde fayda vardır.**

**`sudo apt-get update && sudo apt-get upgrade`**

Artık kütüphane yüklemelerine geçilebilir.

# NumPy Kütüphanesi
NumPy (Numerical Python), çok boyutlu dizilerle ve matrislerle çalışmamızı sağlayan ve matematiksel işlemler yapabileceğimiz Python dili kütüphanelerindendir. Numpy bugünlerde veri bilimciler tarafından fazlasıyla kullanılmakta.

**`sudo pip3 install numpy`** komutu ile terminal üzerinden yüklenebilmektedir.

# Imutils Kütüphanesi
Imutils çevirme, döndürme, yeniden boyutlandırma, iskeletleştirme, Matplotlib görüntülerini görüntüleme, konturları sıralama, kenarları algılama gibi temel görüntü işleme işlevlerini OpenCV ve hem Python 2.7 hem de Python 3 ile çok daha kolay hale getirmek için bir dizi kolaylık işlevi.

**`sudo pip3 install imutils`** komutu ile terminal üzerinden yüklenebilmektedir.

# SciPy Kütüphanesi
Python’un Numpy uzantısına dayanan matematiksel algoritmalar ve kolaylık işlevlerinin bir koleksiyonudur. Kullanıcıya veriyi manipüle etmek ve görselleştirmek için üst düzey komutlar ve sınıflar sunarak etkileşimli Python oturumuna önemli güç katar. SciPy ile etkileşimli bir Python oturumu, MATLAB, IDL, Octave, R-Lab ve SciLab gibi sistemler ile yarışan veri işleme ve sistem prototipleme ortamına dönüşür.

**`sudo pip3 install scipy`** komutu ile terminal üzerinden yüklenebilmektedir.

# Argparse Kütüphanesi
Yazdığımız her uygulama grafik arayüzüne sahip olmaz. Bazı uygulamalar komut satırına daha uygundur ve bu uygulamalar bazı parametrelere ihtiyaç duyar. argparse modülü kullanıcıdan aldığımız parametreler için yardım mesajları, nasıl kullanıldığına yönelik mesajları üretir. Ayrıca bu modül kullanıcı geçersiz parametre girerse uygun hata mesajını bastırır.

**`sudo pip3 install argparse`** komutu ile terminal üzerinden yüklenebilmektedir.

# Schedule Kütüphanesi
Schedule Belli zaman aralıklarında işlem yapma imkanı sunar. Sistemin otomatik olarak açılış ve kapanış saatleri gibi zamanlama ayarları konfigrasyon dosyası üzerinden ayarlanmaktadır. Konfigürasyon dosyası ile ilgili ayrıntılar ilgili bölümde detaylı anlatılmıştır.

**`sudo pip3 install schedule`** komutu ile terminal üzerinden yüklenebilmektedir.

# OpenCV Kütüphanesi
OpenCV (Open Source Computer Vision) açık kaynak kodlu görüntü işleme kütüphanesidir. 1999 yılında İntel tarafından geliştirilmeye başlanmış daha sonra Itseez, Willow, Nvidia, AMD,  Google gibi şirket ve toplulukların desteği ile gelişim süreci devam etmektedir. Open source yani açık kaynak kodlu bir kütüphanedir ve BSD lisansı ile altında geliştirilmektedir. BSD lisansına sahip olması bu kütüphaneyi istediğiniz projede ücretsiz olarak kullanabileceğiniz anlamına gelmektedir.

Bu kütüphaneyi yüklemek için öncesinde ön gereksinim olan kütüphanelerin kurulması gerekmektedir.

**`sudo apt install build-essential cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev python3-pip python3-numpy`**

Daha sonra ise kaynak dosyadan derlenerek kurulacağı için kendi github sayfasından clone yani kopyalama işlemi bir klasöre gerçekleştirilmelidir.

**`mkdir ~/opencv_build && cd ~/opencv_build`**

**`git clone https://github.com/opencv/opencv.git`**

**`git clone https://github.com/opencv/opencv_contrib.git`**

Son olarak ise Cmake üzerinden derleme ve yükleme işlemleri aşağıdaki gibi gerçekleştirilmelidir.

**`cd ~/opencv_build/opencv`**

**`mkdir build && cd build`**

**`cmake -D CMAKE_BUILD_TYPE=RELEASE 
    -D CMAKE_INSTALL_PREFIX=/usr/local 
    -D INSTALL_C_EXAMPLES=ON 
    -D INSTALL_PYTHON_EXAMPLES=ON 
    -D OPENCV_GENERATE_PKGCONFIG=ON 
    -D OPENCV_EXTRA_MODULES_PATH=~/opencv_build/opencv_contrib/modules 
    -D BUILD_EXAMPLES=ON ..`**

**`make -j2`**

Artık OpenCV kütüphanesi kullanılabilir durumdadır.

# Dlib Kütüphanesi
Dlib gerçek dünya sorunlarını çözmek, karmaşık yazılımlar oluşturmak için makine öğrenimi algoritmaları ve araçları içeren modern bir C++ araç takımıdır. Robotik, gömülü cihazlar, cep telefonları ve büyük yüksek performanslı bilgi işlem ortamları dahil olmak üzere çok çeşitli alanlarda hem endüstride hem de akademide kullanılmaktadır. 

Bu kütüphaneyi yüklemek için öncesinde ön gereksinim olan kütüphanelerin kurulması gerekmektedir.

**`sudo apt-get install build-essential cmake 
    gfortran 
    git 
    wget 
    curl 
    graphicsmagick 
    libgraphicsmagick1-dev 
    libatlas-dev 
    libavcodec-dev 
    libavformat-dev 
    libboost-all-dev 
    libgtk2.0-dev 
    libjpeg-dev 
    liblapack-dev 
    libswscale-dev 
    pkg-config 
    python3-dev 
    python3-numpy 
    python3-pip 
    zip`**

Daha sonra ise kaynak dosyadan derlenerek kurulacağı için kendi github sayfasından clone yani kopyalama işlemi bir klasöre gerçekleştirilmelidir.

**`mkdir -p dlib`**

**`git clone -b 'v19.6' --single-branch https://github.com/davisking/dlib.git dlib/`**

**`cd ./dlib`**

**`sudo python3 setup.py install --compiler-flags "-mfpu=neon"`**

**NOT!!!:** Burada kütüphane yüklemeleri sırasında Swap Size ve Yetersiz Depolama Alanı problemleri ile karşılaşılabilir. Çözümleri için [Karşılaşılan Sorunlar ve Çözümler](https://github.com/barisersoy/B-Eye/wiki/6-%7C-Kar%C5%9F%C4%B1la%C5%9F%C4%B1lan-Sorunlar-ve-%C3%87%C3%B6z%C3%BCmler) sayfasını ziyaret edebilirsiniz.

**NOT2:** OpenCV ve Dlib kütüphanelerinin kurulumu BeagleBone üzerinde uzun(8-10 saat) sürebilmektedir.




