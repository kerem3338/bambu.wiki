**Bambu'yu kurmak**<br>
Bambu için gerekli python sürümü: 3.8+ (3.8'den aşağı sürümlerde hatalar ile karşılaşabilirsiniz!)

<br>
**Dökümantasyon yenilendi [Yeni-dökümantasyon-adresi](https://bambu-engine.glitch.me)**
<br>

### Windows/Linux kurulumu (git ile kurulum)
`git clone https://github.com/kerem3338/bambu`<br>



### Kullanmaya başlamak
`import bambu` bambu'yu dahil etmek<br>
`bambu = bambu.bambu()` bambu'yu tanımlama<br>
`engine_init()` pencere oluşturma (tür: int)<br>

**Motor Ayarları**<br>
`get_engine_path()` motoru çalıştığı dosya konumunu döndürür.<br>
`set_engine_path()` motorun çalıştığı dosya konumunu değiştirir. (ergüman sayısı: 1)<br>

## Ses Oynatmak
bambu ile ses oynatma işlemi için `play()` kullanılır (varsayılan olarak ses dosyanız bir döngü içerisinde oynatılmaz)<br>
`music_play("sound.mid", repeat=True)` ses dosyasını sürekli oynatacaktır<br>
`music_play("sound.mid", repeat=False)` ses dosyasını oynatacaktır<br>
`music_pause()` oynatılan sesi duraklatır<br>
`music_unpause()` sesin duraklatmasını kaldırır<br>
`music_stop()` oynatılan sesi durdur<br>

## Ekran
`set_title()` Pencere başlığını değiştirir (tür: Str)<br>
`set_window_size()` Pencere boyutunu ayarlar (tür: İnt)<br>
`load_icon()` Pencere ikon unu değiştirir (tür: Str)<br>
`background_color()` Arkaplan rengini ayarlar (kullanım: background_color("red"))<br>
`background_color_rgb()` Arkaplan rengini ayaralar (rgb) (Tür: İnt)<br>
`screen_update()` Ekranı günceller<br>
`engine.stop()` motoru kapatır<br>
`loop()` oluşturulan pencerenin kapanmamasını sağlar.<br>
`take_screenshoot()` ekran foroğrafı çeker (gerekli ergüman: 'filename')


(4/8/2021)

