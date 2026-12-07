# UnitRuler

**A unit converter for Android that works offline and shows every unit at once.**
إنشاء أحمد سيد

<p align="center">
  <img src="docs/screenshot-length.png" width="200" alt="Length">
  <img src="docs/screenshot-temp.png" width="200" alt="Temperature">
  <img src="docs/screenshot-cooking.png" width="200" alt="Cooking measures">
  <img src="docs/screenshot-arabic.png" width="200" alt="Arabic">
</p>

## What it does

- Twelve kinds of measurement: length, mass, area, volume, temperature, speed, time, data, pressure, energy and angle.
- Type a number and **every unit updates at the same time**, so you never hunt for the one you want. Tap any unit to carry the value into it and keep going.
- A big keypad that is always on screen, so the phone keyboard never covers the answer.
- Pin the units you use most with the star; they move to the top of the list.
- Copy any value with one tap.
- Temperature handles Celsius, Fahrenheit, Kelvin and Rankine properly, including negative numbers.
- Recent list of what you converted, tap one to go back to it.
- Automatic digits, or fix it at 2, 4 or 6 decimals.
- English and Arabic, with a full right-to-left layout for Arabic. No currency rates and no internet, so it never gives you an out-of-date number.

## Install

Download `UnitRuler.apk` from the [Releases](../../releases) page and open it on your Android phone (allow installs from your browser when asked).

## Build

Open in Android Studio, or run `gradle assembleDebug`. The GitHub Actions workflow builds the APK when a version tag is pushed.

## What was tested

- The conversion maths was checked in Chrome against known values: 1 m to cm, ft and inches, 1 km to miles, 1 kg to pounds, 0 and 100 °C to °F, 98.6 °F back to 37 °C, 0 K to −273.15 °C, 1 L to gallons, 1 cup to millilitres, 100 km/h to mph, GB to MB, 1 acre to m², 1 bar to psi, 1 kcal to kJ, 1 radian to degrees, 1 hour to minutes, 1 year to days, plus round trips in both directions for every category including temperature.
- The interface was driven with a script in Chrome at phone size: keypad entry and backspace, the first digit replacing the starting value, tapping a unit to switch to it, pinning, switching category, the Arabic layout, the decimals setting and the saved state.
- The screenshots above come from those runs.
- The **APK was built by GitHub Actions and was not run on a real Android phone** by the author. If something looks wrong on your device, please open an issue.

---

## بالعربي

**محوّل وحدات لأندرويد يعمل بدون إنترنت ويعرض كل الوحدات مرة واحدة.**
إنشاء أحمد سيد

- اثنا عشر نوعًا من القياس: الطول والكتلة والمساحة والحجم والحرارة والسرعة والوقت والبيانات والضغط والطاقة والزاوية.
- تكتب الرقم فتتحدث **كل الوحدات في نفس اللحظة**، وتضغط على أي وحدة لتنتقل إليها وتكمل منها.
- لوحة أرقام كبيرة تبقى على الشاشة، فلا يغطي كيبورد الهاتف النتيجة.
- ثبّت الوحدات التي تستخدمها كثيرًا بالنجمة فتنتقل إلى أعلى القائمة.
- نسخ أي قيمة بضغطة، وقائمة بآخر ما حوّلته.
- الحرارة تشمل مئوية وفهرنهايت وكلفن ورانكين مع الأرقام السالبة.
- عربي وإنجليزي مع اتجاه كامل من اليمين لليسار. بدون أسعار عملات وبدون إنترنت، فلا يعطيك رقمًا قديمًا.

**التثبيت:** نزّل ملف `UnitRuler.apk` من صفحة Releases وافتحه على هاتفك.

**الاختبار:** الحسابات جُرّبت في كروم على قيم معروفة (المتر والكيلومتر والكيلوجرام والدرجات واللتر والكوب والسرعة والبيانات والفدان والبار والسعر والراديان والوقت) مع تحويل ذهاب وعودة لكل نوع. والواجهة جُرّبت آليًا بحجم الهاتف. ملف APK بُني عبر GitHub Actions ولم يُجرَّب على هاتف حقيقي.

## License

MIT
