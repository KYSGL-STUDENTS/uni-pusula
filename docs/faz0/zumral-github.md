##Git, bilgisayarımda çalışan ve dosyalardaki Yaptığım değişikliklerin geçmişini tutan bir programdır. GitHub ise Git projelerimi internette sakladığım ekibimle paylaştığım sitedir. Oyun benzetmesiyle: Git kayıt alma sistemi, GitHub kayıtlarımın durduğu ortak bulut.
##Repo (repository) Projemin klasörüdür. İçinde kodlar, belgeler (README.md gibi) ve tüm değişiklik geçmişi bulunur.
##Commit yaptığım değişikliklerin bir “kayıt noktası”dır.Neyi değiştirdiğini kısa ve net söyler.
Kötü: güncelleme
İyi: README'ye kurulum adımlarını ekle
##Push Ve Pull Kendi kaydımı GitHub’a yollamak push, güncel olanı bilgisayarıma çekmek pull.
##Branch: Ana koda dokunmadan açılan yan yol; ekibimdeki Kişilerin işini bozmamak için.
##Pull request: "Branch'imdeki değişiklikleri inceleyip main'e ekler misiniz?" isteği. Böylece başkası kodu kontrol eder, yorumlarını yazar ve hatalar main'e girmeden yakalanır.
##Merge ve merge conflict: Merge, ayrı branch'lerde yapılan işleri bir araya getirmek demek. Mesela ben bir satırı değiştirdim, arkadaşım da aynı satırı başka şekilde değiştirdi. Git hangimizinkinin kalacağına karar veremiyor ve merge conflict çıkıyor. O zaman dosyayı açıp doğru olanı kendimiz seçiyoruz, sonra tekrar commit atıyoruz.
##Issue: Yapılacak bir iş, hata ya da fikir olduğunda açtığımız kayıttır. Ekibimdeki kişiler bu kayıtları birbirine atayabilir, altında konuşup tartışabiliriz İş tamamlandığında da kapatılır. Ekran görüntüsündeki görev de aslında bir issue'dur.
##Bir görevin ilerleyişi şöyle oluyor:

Önce yapılacak iş için bir issue açılıyor ve bir kişiye atanıyor.

Atanan kişi bunun için yeni bir branch oluşturuyor.

Gerekli değişiklikleri yapıp commit atıyor.

Daha sonra branch'i GitHub'a gönderiyor (push).

Pull request açarak yaptığı değişiklikleri incelemeye sunuyor.

Ekip değişiklikleri kontrol ediyor, eksik veya hatalı yerler varsa düzeltilmesini istiyor.

Her şey onaylandıktan sonra main branch'e merge ediliyor ve issue kapatılıyor.

##Hâlâ anlamadıklarım
Merge ve merge conflict: kısmını tam anlamadım





