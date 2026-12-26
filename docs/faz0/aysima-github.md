# Faz 0 - GitHub Araştırmam
## 1.Git nedir, GitHup nedir?Farkı ne?
Git:Projelerimizin günlüğü gibi diyebiliriz yaptığımız değişiklikleri commit ile not ederek kaydeder ve istediğimiz zaman dönüp değiştire biliriz gerekirse eski halinede döndüre biliriz.
GitHub'a da günlüğümüzün bir kopyasının koyduğumuz internetteki bir kütüphanedir istersek bunu herkese açık hale getire bilir ya da tek bizde göre biliriz.     
Git ve GitHub farkı:Git günlüğün yazılmasını sağlayan aracımızdır ve internet olmadan da değişikliklerini kaydeder
GitHub ise günlüğün kopyasınızı koyduğumuz kütüphanedir.İnternettedir ve yedeklemelerin izin verildikleriyle paylaşımasını ve birlikte çalışmayı sağlar.       
## 2.Repo nedir? Bir repoda neler bulunur? 
Proje dosyalarını ve ilk commit'ten itibaren kaydedilen tüm değişiklikleri geçmişte bir arada tutar.Yani günlüğümüzün ilk günden itibaren bugüne kadar yazdıklarımızı bütün kayıtlarını tutan defterde diyebiliriz.
## 3.Commit nedir? İyi bir commit mesajı nasıl yazılır? Kötü bir örnek ve iyi bir örnek ver.
Commit projelerimizde yaptığımız değişiklikleri açıkayıcı bir notla kaydetmektedir;böylce sonradan neyi değiştirebileceğimizi görebilir ve gerekirse o hale geri dönebiliriz.

İyi bir commit mesajı için daha net ve anlaşılır şekilde yazarız neyi değiştirdiğini anlarız.
Kötü commit daha çok anlaşılmayan ve net olmayan ve neyi değiştirdiğimizi anlayamayız.
İyi örnek
git commit -m "Ana sayfa arama kutusu ekle"
Kötü örnek
git commit -m "Bir şeyler değiştidim"
## 4.Push ve pull nedir? Hangisi ne zaman kullanılır?
Push bilgisayarımdaki commitler GitHub'a göndermektedir;pull ise GitHub'daki yenilikleri bilgisayarıma almaktır.
Push(gönder):Yeni kayıtları kütüphaneye görür.
Pull(al):Kütüphanediki yeni kayıtları sana getirir.
Pull ne zaman kullanılır?
Çalışmaya başlamadan önce, güncel kod üzerinde çalışmak için.
Ekip arkadaşların değişiklik gönderdiğinde.
Push'un, uzakta sende olmayan commit'ler olduğu için reddedildiğinde.
Push ne zaman kullanılır?
Commit'lerini başkalarıyla paylaşmak istediğinde.
Çalışmanı yedeklemek istediğinde.
Pull Request açmadan veya açık olanı güncellemeden önce.
## 5.Branch nedir? Ekipte neden herkes kendi branch'inde çalışır?
Branch karalama defteri gibi düşüne biliriz eğer oradaki çalışmayıbeğenirsek main'e yani asıl yere ekleriz.
Ekipte neden ayrı branch kullanılır böyle olması daha iyi yarım ya da hatalı işler varsa asıl projeyi bozmaz ve başka birisinin çalışması bozmaz.
## 6. Pull request nedir? Neden doğrudan ana dala (main) değişiklik eklemek yerine pull request açarız?
Pull request bir branch'daki değişikliklerin  incelenip mainle birleştirilmesi için açılan istektir.
Çünkü main herkesin güvendiği asıl defterdir meine yazarsak hata kontrol edilmeden herkese ulaşır Pull request kontrol kapısı koyar.
## 7.Merge nedir? "Merge conflict" (birleştirme çakışması) ne demek, ne zaman olur?
Merge (birleştirme), bir branch'teki değişiklikleri başka bir branch'e katmaktır.
Merge conflict, ise Git'in ikisinden handisini yazacağımı bilemedim sen karar ver  demesi olarak örnekleyebiliriz.
ne zaman olur?Genelde iki kişi aynı yeri farklı şekilde değiştirdiğine.
Nasıl çözülür? Hangisinin kalacağına karar verir dosyayı düzeltir ve kaydedersin.
## 8.Issue nedir? Bir ekip issue'ları nasıl kullanır?
Issue projedeki hataları ve yapılacak işleri not edip takip ettiğimiz kayıttır ekip bu sayede kimin n üzerine çaloştığını görebilir.
Ekip issue'ları hataları ve yapılacak işleri yazmak görev paylaşmak ve işlerin durumunu öğrenmek için kullanabilir.

## 9.Bir yazılım ekibinde bir görev baştan sona GitHub'da nasıl ilerler? (issue → branch → commit → push → pull request → merge) Kendi cümlelerinle adım adım anlat.
Issue:Öncelikle kimin ne iş yapacağını not ederiz kimin ne yapacağı belli olsun. 
Branch: Main'i bozmamak için kendimize bir karalama defteri açarız.
Commit: Orada yaptığımız değişikleri açıklayıcı bir notla günlüğe kaydederiz
Push: Bu kayıtları internetteki kütüphaneye göndeririz yani GitHub'a göndeririz.
Pull request:Asıl yere kaydetmeden önce ekibimizin kntrol etmesiniz isteriz düzeltme varsa yapıp yaniden göndeririz.
Merge:Onaylanınca çalışmamızı maine kaydederiz.Issue da kapatırız.

