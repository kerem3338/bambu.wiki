## Bambu'yu kurmak
Bambu için gerekli python sürümü: 3.8+ (3.8 sürümlerde hatalar ile karşılaşabilirsiniz!)

***

### Windows/Linux kurulumu (git ile kurulum)
`git clone https://github.com/kerem3338/bambu`<br>

### pip kurulumu
(yakında)<br>


### Kullanmaya başlamak
`import bambu` bambu'yu dahil etmek<br>
`bambu = bambu.bambu()` bambu'yu tanımlama<br>
`engine_init(500, 500)` pencere oluşturma<br>

## Ses Oynatmak
bambu ile ses oynatma işlemi için `play()` kullanılır (varsayılan olarak ses dosyanız bir döngü içerisinde oynatılmaz)<br>
`music.play("sound.mid", repeat=True)` ses dosyasını sürekli oynatacaktır<br>
`music.play("sound.mid", repeat=False)` ses dosyasını oynatacaktır<br>
`music.pause()` oynatılan sesi duraklatır<br>
`music.unpause()` sesin duraklatmasını kaldırırzbrZ
`music.stop()` oynatılan sesi durdur<br>

## Görsel/Çizim
`background()` arkaplan rengini ayarlar (rgb ile)
(6/7/2021)

