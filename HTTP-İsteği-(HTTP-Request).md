# Giriş
Eklentiniz içinde harici bir HTTP isteği oluşturmak için **HTTPRequestHelper** sınıfını kullanabilirsiniz. CORS sorunu yaşamamak için bu sınıfa entegre edilmiş bir Cors Proxy server yardımcısı da mevcuttur. 

# Kullanılabilir Nitelikler
|Nitelik|Veri Türü|Seçenekler|Varsayılan|Açıklama|
|--|:--:|--|--|--|
|CorsProxy=|Boolean|True, False|False|İstek öncesinde Cors Proxy'nin kullanımını ayarlar. True, Cors Proxy kullanır.|
|Method=|String|POST, GET, PUT, DELETE, OPTIONS|GET|HTTP isteği için method'u belirler.|
|Auth=|String|Header Başlığı|False|Header Başlığı olarak kullanılır. Auth kullanılmayacaksa False gönderilir.|
|AuthValue=|String|-|Null|Auth başlığının değeri olarak belirlenir. Auth=False ise boştur.|
|Url=|String|-|Null|İstek yapılacak URL adresi. HTTPS ile başlamalıdır.|
|Data=|String, Object|-|Null|İstek ile gönderilecek veri tanımlayıcısıdır.|
|Send()|-|-||İsteği başlatır.|
|Status()|Int|-||HTTP isteği için karşı sunucudan alınan HTTP Status kodunu döner. Send() komutundan sonra kullanılır.|
|Result()|String|-||HTTP isteği için karşı sunucudan alından Text cevabı döner. Send() komutundan sonra kullanılır.|
|CorsStatus()|Boolean|True, False|False|CORS Sunucusunun aktif olarak kullanılıp kullanılmadığını döner. Send() komutundan sonra kullanılır.|
|Header(Key)|String|-||HTTP isteği sonucunda gelen Header verilerini alır. Send() komutundan sonra kullanılır.|

# Örnek Kullanım
```asp
<%
Set HTTPRequest = New HTTPRequestHelper
    HTTPRequest.CorsProxy   = True
    HTTPRequest.Method      = "GET"
    HTTPRequest.Auth        = "Authorization" 
    HTTPRequest.AuthValue   = "Bearer xxxx-TOKEN-KEY-xxxx-xxxx"
    HTTPRequest.Url         = "https://api.github.com/repos/RabbitCMS-Hub/gtmetrix-blocker-plugin/releases/latest"
    HTTPRequest.Data        = ""
    HTTPRequest.Send()
    
    Response.Write "<h5>HTTP Status: "& HTTPRequest.Status()  &"</h5>"
    Response.Write "<h5>Cors Status: "& HTTPRequest.CorsStatus() &"</h5>"
    Response.Write "<h5>HEADER: "& HTTPRequest.Header("served-by") &"</h5>"
    Response.Write "<h5>HEADER: "& HTTPRequest.Header("content-type") &"</h5>"
    Response.Write "<h5>URL: "& HTTPRequest.Url() &"</h5>"
    Response.Write "<pre>"& HTTPRequest.Result() &"</pre>"

Set HTTPRequest = Nothing
%>
```

