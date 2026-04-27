# 🚀 Chai.js Assertion Mapping for No-Code API Testing 

Bu proje, karmaşık Chai.js dökümantasyonunu, **No-Code API Test** araçları için optimize edilmiş, testçi odaklı (QA-Centric) bir veri modeline dönüştürmek amacıyla hazırlanmıştır. 

## 🎯 Vizyon
Yazılımcı odaklı teknik terimler yerine, bir QA mühendisinin API test süreçlerinde kullandığı "Ortak Dili" (Common Language) yakalamak ve bu yapıları düşük kodlu (low-code) platformlarda "puzzle" parçaları gibi konumlandırmak.

---

## 📊 Assertion Tablosu

Aşağıdaki tablo, bir API test senaryosunun %85'ini kapsayacak en kritik assertion yapılarını içerir.

| Assertion Türü | Kullanım Alanı (UI Kategorisi) | Aldığı Parametre (UI Girdisi) |
| :--- | :--- | :--- |
| **`.equal`** | Status Code (Durum Kodu) | `@param { Number } expected` *(Örn: 200, 201, 404)* |
| **`.oneOf`** | Status Code (Durum Kodu) | `@param { Array } expectedArray` *(Örn: [200, 204])* |
| **`.within`** | Status Code (Durum Kodu) | `@param { Number } min`, `@param { Number } max` *(Örn: 200 ile 299 arası)* |
| **`.isBelow`** | Response Time (Yanıt Süresi) | `@param { Number } limit` *(Milisaniye, Örn: < 500)* |
| **`.isAtMost`** | Response Time (Yanıt Süresi) | `@param { Number } limit` *(Milisaniye, Örn: <= 500)* |
| **`.property`** | Headers (Başlıklar) | `@param { String } propertyName` *(Örn: 'content-type')* |
| **`.include`** | Headers (Başlıklar) | `@param { String } value` *(Örn: 'application/json')* |
| **`.match`** | Headers (Başlıklar) | `@param { RegExp } regex` *(Örn: Bearer token formatı kontrolü)* |
| **`.exists`** | Response Body (Şema / Varlık) | Parametre almaz. *(Bu alan JSON'da dönüyor mu?)* |
| **`.notExists`** | Response Body (Şema / Varlık) | Parametre almaz. *(Bu alan kesinlikle dönmemeli)* |
| **`.typeOf`** | Response Body (Şema / Tip) | `@param { String } type` *(Açılır liste: string, number, boolean, array, object)* |
| **`.hasAllKeys`** | Response Body (Şema / Obje) | `@param { Array } keys` *(Örn: ['id', 'name', 'email']) - Tüm anahtarlar olmalı.* |
| **`.hasAnyKeys`** | Response Body (Şema / Obje) | `@param { Array } keys` *(Örn: ['phone', 'mobile']) - En az biri olmalı.* |
| **`.equal`** | Response Body (Değer - Kesin Eşit) | `@param { Mixed } expectedValue` *(Beklenen tam değer)* |
| **`.notEqual`** | Response Body (Değer - Eşit Değil) | `@param { Mixed } expectedValue` |
| **`.isAbove`** | Response Body (Değer - Sayısal) | `@param { Number } value` *(Örn: price > 0 olmalı)* |
| **`.isBelow`** | Response Body (Değer - Sayısal) | `@param { Number } value` |
| **`.isTrue`** | Response Body (Değer - Mantıksal) | Parametre almaz. |
| **`.isFalse`** | Response Body (Değer - Mantıksal) | Parametre almaz. |
| **`.isNull`** | Response Body (Değer - Boşluk) | Parametre almaz. |
| **`.isNotNull`** | Response Body (Değer - Boşluk) | Parametre almaz. |
| **`.include`** | Response Body (Dizi / Arama) | `@param { Mixed } item` *(Dizinin içinde bu eleman var mı?)* |
| **`.notInclude`** | Response Body (Dizi / Arama) | `@param { Mixed } item` *(Dizinin içinde bu eleman OLMAMALI)* |
| **`.lengthOf`** | Response Body (Dizi / Boyut) | `@param { Number } length` *(Diziden tam X adet veri dönmeli)* |
| **`.isEmpty`** | Response Body (Dizi / Boyut) | Parametre almaz. *(Dizi [ ] olarak mı döndü?)* |
| **`.isNotEmpty`** | Response Body (Dizi / Boyut) | Parametre almaz. *(Dizi içinde en az 1 eleman var mı?)* |
| **`.deepEqual`** | Response Body (Derin Karşılaştırma) | `@param { Object } expectedObject` *(İç içe geçmiş tüm JSON yapısını birebir karşılaştır)* |
| **`.match`** | Response Body (Regex / Format) | `@param { RegExp } regex` *(Dönen metin Email, TC Kimlik veya Tarih formatında mı?)* |

---

## 🧩 Örnek Veri Modeli
Bu tablonun bir no-code arayüz bileşeninde (UI) arka planda nasıl tutulabileceğine dair basit bir JSON örneği:

```json
{
  "ui_category": "Response Body (Şema / Tip)",
  "ui_label": "Type Of",
  "chai_method": ".typeOf",
  "input_type": "dropdown",
  "expected_options": ["string", "number", "boolean", "array", "object"]
}
```

---

## 👨‍💻 Yazar (Author)
**Furkan Çetiner**
- GitHub: [@FurkanCetinerr](https://github.com/FurkanCetinerr)
- *Bu çalışma, Tigris Test A.Ş. bünyesinde gerçekleştirilen uzun dönem staj programı kapsamında, QA test otomasyon süreçlerini standartlaştırmak ve test ekipleri için ortak bir dil oluşturmak amacıyla hazırlanmıştır. Yeni assertion eşleştirmeleri için Pull Request (PR) gönderebilirsiniz.*

## 📄 Lisans (License)
Bu proje **MIT Lisansı** ile lisanslanmıştır. Daha fazla bilgi için `LICENSE` dosyasına göz atabilirsiniz. İstediğiniz gibi alıp kendi no-code araçlarınızda kullanabilirsiniz.
