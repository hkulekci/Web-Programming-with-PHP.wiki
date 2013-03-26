**HTML sayfası nedir?**
HTML (Hypertext Markup Language) diğer bir adıyla Zengin Metin İşaret Dili; web sayfalarını oluşturmak için günümüzde kullanılan en yaygın metin dilidir. Bu da size bugüne kadar gördüğünüz bütün web sayfalarının HTML içerdiğini gösterir. Fakat HTML bir programlama dilidir. Tek başına hesaplamalar, kısıtlamalar, veri işleyip değerlendiren programlar yapamaz. Size sadece gösterim biçimini sunar. Yani  yazı tiplerinin büyüklüğünü, renklerini, tablolar oluşturmamızı,ekrandaki yerlerini vb. görsel özellikleri değiştirebilmemizi sağlar. Bu görsel özellikleri daha sonra değineceğiz. 
**HTML Kodunu nerede yazarım?**
İşletim sisteminizdeki herhangi bir text editoru(Notepad vs.) kullanarak herhangi bir browserda çalışabiliriz. Fakat size sağladığı avantajları ele alırsak Sublime Text Editor'u kullanmayı tavsiye ediyorum. İlk önce editorümüzü açtıktan sonra bilgisayarımıza nereye kaydedeceğimizi belirleyip 'dosya_adi.html' ya da 'dosya_adi.htm' olarak kaydediyoruz ve kaydettiğimiz yerin path'ini ve uzantısıyla beraber dosya adını yazıp browserda çalıştırıyoruz. 
**HTML kodunu nasıl yazarım?**
HTML dilinde açtığını kapat mantığı geçerlidir. Hangi tag'ı açıyorsak onu kapatmalıyız. Örneğin; <tag>...</tag>. Bir HTML <html> ile başlar </html> ile biter.
İlk örnek:
<html>
Merhaba
</html>
Seçtiğimiz editör'e yazdıktan sonra 'dosya_adi.html' yada 'dosya_adi.htm' olarak kaydedip, browser'a path'ini yazıp çalıştırıyoruz.
HTML genel bir iskelet yapısı mevcuttur ve HTML PHP,javascript, jquery, ajax, css gibi bir çok dile de ev sahipliği yapmaktadır. 
Genel iskelet:
<html>
<head>
<title></title>
</head>
<body>
merhaba
</body>
</html> 
_**<html></html> :**_ <html> tagı bir web sayfasında bulunan ilk tagdır. Bu bir html dosyası yani web sayfası denir. Bütün taglar <html></html> tagının içerisinde yazılır.Bu tagın hiç parametresi yoktur.
<head> </head> : <head> tagı bir web sayfasının başını oluşturur. <head></head> tagları arasına yazılacak herhangi bir şey sayfada görünmez. Bu tagın içine javascript,php,css kodları eklenir.  Bu tagın hiç parametresi yoktur. Javascript ve CSS kodları HTML'e tanıtmak için aşağıdaki kodu inceleyin.
Örneğin:
<head>
<script>
   "Javascript kodu"
</script>
<style>
   "CSS kodu"
</style>
</head>
_**<title></title> :**_ <title>Başlık</title> tag'ı içinde yazılan web sayfanızın başlığı olacaktır ve browser penceresinin başlık çubuğunda görünecektir.<title> tagı <head></head> tagının içerisinde yazılır.
_**<body> </body> :**_ Bu tag web sayfasının görünen bütün formların, yazıların, resimlerin içine yerleştirildiği tagdır. Bu tagın içinde kullanılan elemanları, özellikleri, formatları www.w3schools.com'dan inceleyebilirsiniz.

