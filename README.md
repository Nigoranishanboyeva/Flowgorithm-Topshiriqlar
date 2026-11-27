# Flowgorithm-Topshiriqlar

2-topshiriqlar — Flowgorithm

Mavzu: Algoritmlar, o‘zgaruvchilar va shart operatorlari.

1-topshiriq. Qaysi blok kerak? 
Vazifa	Blok	Blok ichida nima yoziladi
                                     a) Yoshini so‘rash	Input	yosh
b) Narxni 2 barobar oshirish	Assign	narx = narx * 2
                                           c) Yosh 16 dan katta yoki tengligini tekshirish	If	yosh >= 16
d) Xush kelibsiz matnini chiqarish	Output	"Xush kelibsiz!"
                                   e) Ball o‘zgaruvchisini yaratish	Declare	ball: Integer
2-topshiriq. Turni tanlang
Ma’lumot	Tur	Sabab
a) O‘quvchining ismi	String	Matn
                            b) O‘quvchilar soni	Integer	Butun
c) Bo‘yi (1.62)	Real	Kasr
                         d) Telefon raqami	String	Matn
e) ID kartasi bormi yoki yo‘qmi	Boolean	Mantiqiy
                          f) Haroratning o‘rtacha qiymati	Real	Kasr
3-topshiriq. Ijrochi bo‘ling

Berilgan algoritm:

a = 4
b = a * 3
c = b - a + 2
Blok	a	b	c	Konsolda
Input a	4	—	—	
Assign b = a * 3	4	12	—	
Assign c = b - a + 2	4	12	10	
If c > 10	4	12	10	False
Output	4	12	10	Kichik 10

a) a = 4 bo‘lsa: Kichik 10.

b) a = 5 bo‘lsa:

b = 5 * 3 = 15
c = 15 - 5 + 2 = 12

Javob: Katta 12.

c) «Katta» chiqaradigan eng kichik butun a:

c = 2a + 2

2a + 2 > 10

a > 4

Javob: 5, chunki 5 dan boshlab c qiymati 10 dan katta bo‘ladi.

4-topshiriq. Xato-detektiv
Xato	Nega xato?	Qanday tuzatiladi?
narx qiymati berilmagan	Narx noma’lum	Assign narx = 4500
jami e’lon qilinmagan	O‘zgaruvchi yaratilmagan	Declare jami: Integer
soni e’lon qilinmagan	O‘zgaruvchi yaratilmagan	Declare soni: Integer
Output jami oldin yozilgan	Jami hali hisoblanmagan	Output oxirida yoziladi

To‘g‘ri sxema:

Main → Declare narx, soni, jami: Integer → Assign narx = 4500 → Input soni → Assign jami = narx * soni → Output jami → End

5-topshiriq. Flowgorithm'da «ID karta» 

Dastur algoritmi:

Main → Declare yil, yosh, N: Integer → Input yil → Assign yosh = 2026 - yil → If yosh >= 16

True: Output "ID karta olishingiz mumkin"

False: Assign N = 16 - yosh
Output "Yana " & N & " yil kuting"

→ End

Sinov jadvali:

Kiritilgan yil	Kutilgan natija	Dastur chiqargani	To‘g‘rimi?
2008	ID karta olishingiz mumkin	ID karta olishingiz mumkin	Ha
2010	ID karta olishingiz mumkin	ID karta olishingiz mumkin	Ha
2012	Yana 2 yil kuting	Yana 2 yil kuting	Ha
2009	ID karta olishingiz mumkin	ID karta olishingiz mumkin	Ha

Savol: Qaysi qator chegaradagi son va nega u eng muhim test?

Javob: 2010-yil chegaradagi son, chunki 2026 - 2010 = 16. Aynan 16 yoshda ID karta olish mumkinligini tekshiradi.

Fayl nomi: Familiya_21_id.fprg

6-topshiriq. O‘z dasturim 

Tanlangan mavzu: b) Harorat

Dastur algoritmi:

Main → Declare harorat: Real → Input harorat → If harorat < 0

True: Output "Muzlaydi, issiq kiyining"

False: Output "Muzlamaydi"

→ End

Sinov jadvali:

Kiritilgan qiymat	Kutilgan natija	Dastur chiqargani
-5	Muzlaydi, issiq kiyining	Muzlaydi, issiq kiyining
0	Muzlamaydi	Muzlamaydi
10	Muzlamaydi	Muzlamaydi

Chegaradagi son: 0, chunki 0 dan past bo‘lmagan haroratda dastur «Muzlamaydi» natijasini chiqaradi.

O‘zimni tekshiraman
6 ta blokni taniyman va vazifasini bilaman.
O‘zgaruvchiga to‘g‘ri tur tanlay olaman.
Sxemani qog‘ozda bajara olaman.
Chegaradagi son bilan dasturni sinay olaman.


Xulosa: Ushbu topshiriqlar orqali Flowgorithm bloklari, o‘zgaruvchilar turlari, shart operatorlari va algoritmlarni bajarishni o‘rgandim.
