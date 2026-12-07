# Erkek ses ayarı (Netim tanıtım/kullanım videoları)

Referans: "Netim nedir" Tanıtım A, erkek sürüm (`posts/2026-12-03-video-01-v2/video_erkek.mp4`).
Kaynak: `C:\netim-videolar\01-netim-nedir\calisma\ses_erkek\kaynak.json` → `{"ses": "Achird", "model": "gemini-3.8-flash-tts"}`.

## Ayar (tek kaynak)
`C:\netim-videolar\_ortak_tts.json`:
- model: `gemini-3.8-flash-tts`
- sesler: `kadin` = `Achernar`, **`erkek` = `Achird`**
- üslup (Türkçe): sınava hazırlanan bir lise öğrencisine konuşan, sakin, sıcak ve samimi bir Türk koç. Doğal tempo, cümle sonlarında hafif duraklama, abartılı neşe yok, reklam spikeri gibi değil.
- üslup (İngilizce, modele giden yönerge): "A calm, warm and sincere Turkish study coach talking to a high-school student preparing for exams. Natural pace, slight pauses at sentence ends, no exaggerated cheerfulness, not like an advertising announcer."

## Çağrı biçimi
`C:\netim-videolar\_betik\seslendir.py` → `uret`:
- istem: "Read the following Turkish text aloud. Style: <uslup_en> Pause about one second between paragraphs:" + metin
- `speechConfig.languageCode = tr-TR`, `prebuiltVoiceConfig.voiceName = <ses adı>`, `responseModalities = AUDIO`
- Çıktı 24 kHz (ya da dönen `rate`) mono 16 bit WAV.

## Seçim
Kurguda ses tek ayarla seçilir: `NETIM_SES=kadin` (varsayılan) ya da `NETIM_SES=erkek` (`kur_tur.py`).
Ses adı `_ortak_tts.json` içindeki `sesler` tablosundan okunur; kadın ayarı değişmedi.

## Doğrulama
`seslendir.py <klasör> dogrula <etiket>` her satırı yazıya döktürür; 6 satırlık gruplarla çağrılır.
Bölge zaman aşımına uğrarsa (ör. EU) betik global uç noktaya geçer.

## Kullanım 1 (2026-12-07)
Aynı ayarla üretildi: ses `Achird`, ham süre 58,2 sn → kırpma sonrası 57,9 sn, kurgu 55,0 sn.
Doğrulamada satırlar anlamca tuttu. s3a ("Şimdi kartı …") ilk üretimde "Şimdiki kartı" okundu; yalnız o satır aynı ses ve düz metinle yeniden üretildi (yönergesiz; kısa tek satırda yönerge sesli okunuyor), kesildi ve doğrulandı. Diğer satırlar değişmedi.

## Bilinen tuzak
Kısa tek satırda yönerge ("Read the following Turkish text aloud…") sesli okunabiliyor; toplu metinde olmuyor. Tek satır gerekiyorsa düz metin kullan ve yazıya döktürerek doğrula.
Modelin kuyruğunda ~0,1 sn'lik bir patlama oluyor; konuşmadan sonraki ilk uzun duraklamada kes.
