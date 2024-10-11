# React ile ilgili sorular:
## React'in temel yapısı nedir? React bileşenleri nasıl çalışır, ve state (durum) yönetimi neden önemlidir?
---
State (Durum) Yönetimi: Bir bileşenin içinde sakladığı, zamanla değişebilen verilerdir. State, bileşenin o anki "durumunu" yansıtır ve bu durum değiştiğinde bileşen yeniden render edilir. Örneğin, bir sayaç uygulamasında sayının o anki değeri state olarak saklanır.

## Props nedir ve state ile arasındaki fark nedir?
---
Props (Özellikler): Bileşenler arası veri aktarımı sağlar. Bir bileşene dışarıdan gelen verilerdir ve değiştirilemezler. Örneğin, bir liste bileşenine dışarıdan bir liste verisi "prop" olarak aktarılabilir.

## React Hook'ları biliyor musun? Özellikle useState ve useEffect hook'larını açıklayabilir misin?
---
React Hook'ları: Fonksiyonel bileşenlerde state ve lifecycle işlemlerini yönetmene yarayan fonksiyonlardır.
- useState: Bir bileşende state oluşturmak ve yönetmek için kullanılır.
- useEffect: Bileşenin yaşam döngüsündeki yan etkileri (API çağrıları, DOM güncellemeleri vb.) yönetmek için kullanılır.

## Bir projede, component lifecycle'ını (bileşen yaşam döngüsü) nasıl yönetirsin?
