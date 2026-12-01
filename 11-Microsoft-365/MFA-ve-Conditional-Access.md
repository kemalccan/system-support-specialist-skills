<sub>[🏠 Ana Sayfa](../README.md) › [Microsoft 365](README.md) › MFA ve Conditional Access</sub>

# MFA ve Conditional Access (Koşullu Erişim)

Hesap ele geçirme saldırılarının (phishing, parola sızıntısı, password spraying) en etkili önlemi **MFA**'dır. Kavram: [Ağ Güvenliği › Zero Trust](../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md#zero-trust)

## MFA'yı Açmanın 3 Yolu
| Yöntem | Lisans | Açıklama |
|---|---|---|
| **Security defaults** | Ücretsiz (tüm tenant'lar) | Tek tıkla: tüm kullanıcılar için Authenticator ile MFA, eski (legacy) kimlik doğrulamayı engeller. Yeni tenant'larda varsayılan açıktır. **Conditional Access kullanmayan küçük işletmeler için önerilen** |
| **Conditional Access** | Entra ID P1 (Business Premium, E3 vb.) | Koşula göre esnek kurallar. Açıldığında security defaults kapatılır |
| Per-user MFA (eski) | - | Kullanıcı bazında; Microsoft Conditional Access'e geçişi öneriyor |
Security defaults: Entra admin center → **Overview → Properties → Manage security defaults**

## MFA Yöntemleri (Güçlüden Zayıfa)
| Yöntem | Not |
|---|---|
| **FIDO2 güvenlik anahtarı / Passkey** (Authenticator'da passkey dahil) | **Phishing'e dayanıklı**; en güçlü |
| **Windows Hello for Business** | Phishing'e dayanıklı, cihaza bağlı |
| Sertifika tabanlı (CBA) | Akıllı kart |
| **Microsoft Authenticator** (bildirim + **numara eşleştirme**) | Yaygın ve kullanışlı; numara eşleştirme "MFA fatigue" (bildirim bombardımanı) saldırılarını önler |
| Donanım/yazılım OATH token (6 haneli kod) | |
| SMS / sesli arama | **En zayıf** (SIM swap riski); sadece yedek yöntem olarak |
- Yöntemler: Entra admin center → **Protection → Authentication methods → Policies**
- Kullanıcının kendi yöntemlerini yönetmesi: https://mysignins.microsoft.com/security-info
- **Temporary Access Pass (TAP):** Telefonunu kaybeden veya yeni başlayan kullanıcıya süreli tek kullanımlık geçiş kodu (yeni yöntem kaydı için).

## Conditional Access (Koşullu Erişim)
"**Eğer** (kim, hangi uygulama, nereden, hangi cihaz, risk) → **O zaman** (izin ver + MFA iste / uyumlu cihaz şart / engelle)" mantığında politikalar.
Entra admin center → **Protection → Conditional Access → Policies** (hazır **şablonlar** mevcuttur)

### Önerilen Temel Politikalar
| # | Politika | Atama | Koşul | Erişim kontrolü |
|---|---|---|---|---|
| 1 | Yöneticiler için MFA | Yönetici rolleri | Tüm uygulamalar | Require MFA (tercihen phishing-resistant authentication strength) |
| 2 | Tüm kullanıcılar için MFA | All users (break-glass hariç) | Tüm uygulamalar | Require MFA |
| 3 | Legacy authentication engelle | All users | Client apps: Exchange ActiveSync, Other clients | **Block** |
| 4 | Azure yönetimi için MFA | All users | Windows Azure Service Management API | Require MFA |
| 5 | Riskli oturum açma (P2) | All users | Sign-in risk: High/Medium | Require MFA |
| 6 | Riskli kullanıcı (P2) | All users | User risk: High | Require password change |
| 7 | Şirket verilerine sadece uyumlu cihaz | All users | Office 365 | Require compliant device veya hybrid joined → [Intune](Intune-ve-Autopilot.md) |
| 8 | Belirli ülkeler dışından engelle | All users | Locations: izinli ülkeler hariç | Block |
| 9 | MFA kaydını güvenli yerden | All users | User actions: Register security info | Require trusted location veya MFA |

### Uygulama Adımları ve Güvenlik Önlemleri
1. **Break-glass (acil durum) hesapları:** En az 2 adet bulut-only Global Admin hesabı (`breakglass1@kemalck.onmicrosoft.com`), çok uzun parola, FIDO2 anahtarı, kasada saklanır; **tüm CA politikalarından hariç tutulur**, girişleri alarmla izlenir. Yanlış bir politika herkesi kilitlerse kurtarma hesabıdır.
2. Yeni politikayı önce **Report-only** modunda açın; **Sign-in logs → Conditional Access** sekmesinde etkisini inceleyin.
3. **What If** aracı ile belirli bir kullanıcı/koşul için hangi politikaların uygulanacağını test edin.
4. Kademeli olarak **On** yapın; önce pilot grup.
5. **Named locations:** Ofis public IP'lerini "trusted" olarak tanımlayın (ofiste MFA'yı azaltmak isteğe bağlıdır; Zero Trust yaklaşımında konum tek başına güven sebebi değildir).

## Kullanıcı Destek Senaryoları
| Sorun | Çözüm |
|---|---|
| Telefonu değişti/kayboldu, MFA yapamıyor | Kimliğini doğrulayın → Entra admin center → Users → kullanıcı → **Authentication methods** → eski yöntemleri silin veya **Require re-register MFA** → gerekirse **TAP** verin |
| "Bu kaynağa erişemezsiniz" (CA engeli) | **Sign-in logs** → ilgili giriş → **Conditional Access** sekmesi → hangi politikanın neden engellediği görülür |
| Sürekli MFA istiyor | Oturum süresi (sign-in frequency) politikası, tarayıcı çerez/izleme engelleme, cihaz uyumluluğu, PRT (`dsregcmd /status`) |
| Hesap şüpheli/ele geçirilmiş | Hemen: oturum açmayı engelle → `Revoke-MgUserSignInSession` → parola sıfırla → MFA yöntemlerini kontrol et (saldırgan kendi yöntemini eklemiş olabilir) → posta kutusu kurallarını (dışarı yönlendirme) kontrol et → [Exchange](Exchange-Online.md) → sign-in loglarını incele |

## İzleme
- **Sign-in logs:** Entra admin center → Monitoring & health → Sign-in logs (hata kodları, konum, cihaz, CA sonucu).
- **Audit logs:** Kim hangi ayarı/kullanıcıyı değiştirdi.
- **Identity Protection** (P2): Riskli kullanıcılar ve oturumlar, sızdırılmış kimlik bilgileri.

---
<sub>İlgili: [Entra ID](Entra-ID-ve-Hibrit-Kimlik.md) · [Intune](Intune-ve-Autopilot.md) · [Ağ Güvenliği Temelleri](../01-Network-Temelleri/12-Ag-Guvenligi-Temelleri.md)</sub>
