# STEVORA - политика за поверителност

Версия от 9 декември 2026 г. Отнася се за STEVORA OS (от версия 2.0.7), STEVORA за Android и STEVORA за iOS.

**Кой отговаря:** Стефан Божидаров Георгиев, stephan.georgiev13@gmail.com. Пишете на този адрес за въпроси и искания.

## 1. Накратко
STEVORA работи на вашето оборудване, в дома ви. Ние не управляваме облачна услуга, не държим акаунти и **не получаваме** вашите данни: имена, устройства, стаи, снимки, местоположение, записи, пароли. Системата не изпраща доклади за ползване, здраве или грешки нито към нас, нито към Home Assistant.

## 2. Какво се пази и къде
Всичко за дома ви (потребители, настройки, стаи, устройства, история, резервни копия, записът, че сте приели условията) се пази **само на вашето устройство** и в приложенията на вашите телефони. Изтрива се, когато изтриете или преинсталирате системата. Пазете собствено резервно копие извън устройството.

## 3. С кого системата се свързва сама
- **GitHub** (`stefan1318/stevora-os-updates`): проверка и изтегляне на ъпдейти на системата. GitHub вижда IP адреса на връзката ви и версията, която искате. Не изпращаме идентификатори на дома.
- **Страница за вход на iOS** (`stefan1318/stevora-auth` в GitHub): приложението за iOS я зарежда при вход. GitHub вижда IP адреса ви.
- **OpenStreetMap** (`tile.openstreetmap.org`): плочките на картата, само когато отворите карта. Те виждат IP адреса ви и адреса на вашия STEVORA като източник на заявката.
- **Софтуер на Home Assistant**: основата на системата (Home Assistant Core, Supervisor и техните контейнери) се обновява от регистрите на Home Assistant. Тези услуги виждат IP адреса ви.
- **Време и мрежа**: системата ползва стандартни услуги за точно време и връзка с интернет.

## 4. Доклади и анализи
- Автоматичните доклади на Home Assistant (анализи, диагностика, статистика) са **изключени и системата ги държи изключени**.
- STEVORA няма сървър за доклади. В бъдеще може да добавим по желание доклади към нас; ще бъдат **изключени по подразбиране**, ще се включват само с вашето изрично съгласие, ще се описват в тази политика и няма да съдържат имена, адреси, идентификатори на устройства или акаунти.
- Приложението за Android съдържа библиотеката Sentry за доклади за сривове. В нашите версии **не е зададен адрес за изпращане**, затова нищо не се изпраща.

## 5. Услуги, които добавяте вие
Интеграции, гласови услуги, асистенти с изкуствен интелект и известия (Google Firebase за Android, Apple за iOS) изпращат данни към своите доставчици по техните правила. Те са по ваш избор и ние не получаваме тези данни.

## 6. Местоположение и хора
Споделянето на местоположение от телефони, присъствието и разпознаването на хора са по избор. Данните остават във вашата система.

## 7. Деца и сигурност
STEVORA не е насочен към деца като самостоятелни потребители. Ползвайте силни пароли и двуфакторен вход, не отваряйте системата към интернет през обикновен HTTP и пазете резервни копия.

## 8. Вашите права
Данните са ваши и са при вас: можете да ги видите, променяте и изтриете от системата. За всяка обработка от наша страна (например писмо до нас) имате права по GDPR: достъп, поправка, изтриване, възражение и жалба до Комисията за защита на личните данни. Пишете на адреса по-горе.

## 9. Промени
Ако политиката се промени, новата версия е в хранилището със STEVORA, а при съществена промяна системата ще ви попита за приемане отново.

---

# STEVORA - privacy policy

Version of 9 December 2026. It covers STEVORA OS (from version 2.0.7), STEVORA for Android and STEVORA for iOS.

**Who is responsible:** Stefan Bojidarov Georgiev, stephan.georgiev13@gmail.com. Write to this address with questions and requests.

## 1. In short
STEVORA runs on your own hardware, in your home. We run no cloud service, hold no accounts and **do not receive** your data: names, devices, rooms, photos, location, recordings, passwords. The system sends no usage, health or error reports, neither to us nor to Home Assistant.

## 2. What is stored and where
Everything about your home (users, settings, rooms, devices, history, backups, the record that you accepted the terms) is stored **only on your device** and in the apps on your phones. It is deleted when you erase or reinstall the system. Keep your own backup outside the device.

## 3. What the system connects to by itself
- **GitHub** (`stefan1318/stevora-os-updates`): checking for and downloading system updates. GitHub sees the IP address of the connection and the version requested. We send no home identifiers.
- **iOS sign-in page** (`stefan1318/stevora-auth` on GitHub): the iOS app loads it at sign-in. GitHub sees your IP address.
- **OpenStreetMap** (`tile.openstreetmap.org`): map tiles, only when you open a map. They see your IP address and the address of your STEVORA as the request origin.
- **Home Assistant software**: the base of the system (Home Assistant Core, Supervisor and their containers) is updated from Home Assistant's registries. Those services see your IP address.
- **Time and network**: the system uses standard services for accurate time and internet connectivity.

## 4. Reports and analytics
- Home Assistant's automatic reports (analytics, diagnostics, statistics) are **off, and the system keeps them off**.
- STEVORA has no reporting server. We may add optional reports to us in the future; they will be **off by default**, turned on only with your explicit consent, described in this policy, and will hold no names, addresses, device identifiers or accounts.
- The Android app contains the Sentry crash-report library. In our builds **no destination address is set**, so nothing is sent.

## 5. Services you add
Integrations, voice services, AI assistants and notifications (Google Firebase on Android, Apple on iOS) send data to their providers under their rules. They are your choice and we do not receive that data.

## 6. Location and people
Location sharing from phones, presence and person recognition are optional. The data stays in your system.

## 7. Children and security
STEVORA is not aimed at children as independent users. Use strong passwords and two-factor sign-in, do not expose the system to the internet over plain HTTP, and keep backups.

## 8. Your rights
The data is yours and with you: you can view, change and delete it in the system. For anything we process ourselves (for example a message to us) you have GDPR rights: access, rectification, erasure, objection and a complaint to the data protection authority. Write to the address above.

## 9. Changes
If the policy changes, the new version is in the STEVORA repository, and for a material change the system asks you to accept again.
