## Bambu'yu kurmak
Bambu için gerekli python sürümü: 3.8+ (3.8'den aşağı sürümlerde hatalar ile karşılaşabilirsiniz!)

<br>

### Windows/Linux kurulumu (git ile kurulum)
`git clone https://github.com/kerem3338/bambu`<br>

### pip kurulumu
(yakında)<br>


### Kullanmaya başlamak
`import bambu` bambu'yu dahil etmek<br>
`bambu = bambu.bambu()` bambu'yu tanımlama<br>
`engine_init()` pencere oluşturma (tür: int)<br>

## Ses Oynatmak
bambu ile ses oynatma işlemi için `play()` kullanılır (varsayılan olarak ses dosyanız bir döngü içerisinde oynatılmaz)<br>
`music.play("sound.mid", repeat=True)` ses dosyasını sürekli oynatacaktır<br>
`music.play("sound.mid", repeat=False)` ses dosyasını oynatacaktır<br>
`music.pause()` oynatılan sesi duraklatır<br>
`music.unpause()` sesin duraklatmasını kaldırır<br>
`music.stop()` oynatılan sesi durdur<br>

## Ekran
`set_title()` pencere başlığını değiştirir (tür: Str)<br>
`background_color()` arkaplan rengini ayarlar (rgb) (tür: int)<br>
`background_pic()`arkaplan fotoğrafını ayarlar (tür: str)<br>
`screen_update()` ekranı günceller<br>
(6/7/2021)

