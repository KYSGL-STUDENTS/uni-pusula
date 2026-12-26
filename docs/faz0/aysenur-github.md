1. **Git nedir?,Github nedir?İkisi arasındaki fark ne?**
  git kodda yaptığımız değişiklikleri kaydeden platformdur.
  github ise bu projelerin bulunduğu repolarımızın saklandığı yerdir.
  Farkları ise git kendi cihazınızda geçmişinizi tutar,github kodları internette barındırır.
  buda başka insanların kodlarınızı görmesini ve müdahele edebilmelerini sağlar.
2. **Repo nedir?,Bir repoda neler bulunur?**
  Repo yani br depodur yaptığımız değişikliklerin,tüm kod dosyalarımızın bulunduğu yerdir.
  genellikle kod dosyaları,projelerimiz,commitler,branchlar bulunur.
3. **Commit nedir? İyi bir commit mesajı nasıl yazılır? Kötü bir örnek ve iyi bir örnek ver.**
  Commit git dosyasında yaptığımız değişiklikleri ekleme işlemidir.
  iyi bir commit net ve ayrıntılı cevaplardan oluşur.
- iyi örnek= Sayfadaki "hello world" yazısına gri renk ekle.
- Kötü örnek= Sayfadaki yazıya gri renk eklnmeli.
4. **Push ve pull nedir? Hangisi ne zaman kullanılır?**
  push dediğimiz şey kayıtları github repomuza göndermektir."git push" ile
  pull başka bir arkadaşımızın yaptığı değişiklikleri kendimizinkileri ile 
  birleştirme işlemidir"git pull" ile
- push= işi yedekleyip göndermek istediğimiz zaman.
- pull= işe başlamadan önce,yeni bir göreve başlarken.
5. **Branch nedir? Ekipte neden herkes kendi branch'inde çalışır?**
  Branch dediğimiz şey anadalı bozmadan yeni bir değişiklik yapmamızı sağlayan 
  çalışma çizgisidir.Ekipte herkes kendi çalışma çizgisi ile çalışır çünkü birimizin 
  yaptığı değişiklik ana kodu bozmadan eklememizi sağlar.
6. **Pull request nedir? Neden doğrudan ana dala (main) değişiklik eklemek yerine pull request açarız?**
  Pull request yaptığımız değişiklikleri eklemek için bir onay talebidir.
  Direk maine eklememizin sebebi kodda hata varsa görüp düzeltebilmek için temiz bir işlem olsun diye.
7. **Merge nedir? "Merge conflict" (birleştirme çakışması) ne demek, ne zaman olur?**
  Farklı değişikliklerin birbirleriyle çelişen kısımları varsa onları ana dala eklemeden tercihi size bırakan sistemdir.Eş zamanlı yapılan değişikliklerde,aynı satırların farklı şekilde düzenlenmesinde "Merge conflict"olur.
8. **Issue nedir? Bir ekip issue'ları nasıl kullanır?**
  Githubdaki reponuza açılan bir görevdir ne yapılması gerektiğini söyler.
  Ekip issuesları hataları düzeltmek için,görevleri yapmak için,iş bölümünü paylaşmak için.
9. **Bir yazılım ekibinde bir görev baştan sona GitHub'da nasıl ilerler? (issue → branch → commit → push → pull request → merge) Kendi cümlelerinle adım adım anlat.**
  "ıssue" da ilk baş kendimize bir görev tanımlandığını düşünelim  kendi "branch"ımızıda 
  kodlarımızı yazıp görevimizi tamamlarız ardından "commit"le yaptığımız kodları ekleme 
  işlemini gerçekleştirir "push" ile github'a dosyamızı göndeririz.Ardından "pull request"  ile doğruluğunu,hatalarını kontrol eder "merge" ile başkaların yaptığı değişiklikler ile çelişiyor mu diye bakıp yoksa maine eklerizz.:7
  **Anlamadıklarım**
  - Issue de sadece görevler ve hatalara mı bakıyoruz?
  - merge farklı branchlarda bakarken aynı branch içindede olabilir mi?
  

