# FULL DISK SPACE HATASI

SD kart üzerinde işletim sistemi kurulduğunda 16GB bir SD kart kullanmama rağmen BBB üzerinde çalıştırıldığında yaklaşık 4GB disk kapasitesi görünmekte ve bunun büyük bir kısmını işletim sistemi kapsamaktadır. Bu durum bazı kütüphanelerin yüklenmesi esnasında hafıza yetmeme hatası almaktaydım. Araştırmalar sonucunda aşağıdaki scriptin çalıştırılması ile hafıza boyutu SD kart ile aynı boyuta getirilmiştir.

**`cd /opt/scripts/tools/`**

**`./grow_partition.sh`**

Çalıştırılan **grow_partition.sh** scripti işletim sistemiyle beraber gelmektedir ve aşağıdaki resimdeki gibi bir içeriğe sahiptir.

![asdf](https://user-images.githubusercontent.com/7438538/173184049-886c5442-8eae-4d53-946f-17bf211b531e.png)


# YETERSİZ SWAP SIZE HATASI

Swap (Takas) Alanı, işletim sistemi tarafından sabit diskinizde ayrılmış bir bölümdür. İşlenecek veriler ön belleğe (RAM) sığmadığı zaman bu bölüm “RAM”  gibi kullanılır ve böylelikle veri akışının ve proseslerinin devam etmesi sağlanır. Diskinizdeki veri okuma/yazma hızları RAM biriminden çok daha düşük olduğu için swap alanının kullanılması işlemleri yavaşlatır. Linux işletim sisteminde bu alan disk üzerindeki ayrılan bir bölümdür. Fakat Microsoft’a ait işletim sistemlerinde “pagefile.sys” isminde bir dosya oluşturulur, RAM’e sığmayan veri bu alana yazılır ve Windows işletim sistemi kurulumunda ayarlanan boyut ortalama RAM miktarının 1.5 katıdır ve daha sonradan değiştirilebilir. Bu oluşturulan alanı kullanıcı normal olarak göremez; ancak üçüncü parti yazılım üreticilerinin programları ile görmesi mümkündür. Linux işletim sistemlerinde bu alanı kullanıcı belirler, genelde RAM değerinin iki katı olarak ayrılır.

![asdfg](https://user-images.githubusercontent.com/7438538/173184226-f56268df-a8c7-40ff-a587-2e08668962c3.jpg)

Aşağıdaki komutlar ile Swap Size değiştirilebilmektedir.

**`sudo mkdir -v /var/cache/swap`**

**`cd /var/cache/swap`**

**`sudo dd if=/dev/zero of=/var/cache/swap/swapfile bs=1024k count=1000`**

**`sudo mkswap /var/cache/swap/swapfile`**

**`sudo swapon /var/cache/swap/swapfile`**

**`sudo nano /etc/fstab`**

**`/var/cache/swap/swapfile    none   swap   sw   0   0`**

Bu sayede 512 MB RAM'e sahip olan BeagleBone Black için swap size 1GB olarak ayarlanacak ve yüklemelerde problem olmayacaktır. 
