<img src="../Assets/Lab47-Wireless-LANs-By-Bx2.png">

# Lab 47 — Wireless LANs and WLC Configuration

## لاب 47 — الشبكات اللاسلكية وإعداد الـ WLC

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 55 – 70 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

في الشركات الكبيرة محدش بيظبط كل Access Point لوحده. فيه جهاز مركزي اسمه **WLC (Wireless LAN Controller)** بيدير كل الـ APs من مكان واحد. اللاب بيعلمك تدخل على الـ WLC وتعمل شبكتين لاسلكيتين: **Internal** للموظفين و**Guest** للضيوف.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
                  WLC1  172.16.1.10
                    |
                 G1/0/1
                    |
                   SW1  (3650 multilayer)
              /      |       \
         G1/0/2   G1/0/3   G1/0/4
            |        |        |
           AP1      AP2      PC1
            |
   Wireless clients (laptop / phone)
```

| VLAN | Purpose | Network | SSID |
|---|---|---|---|
| 10 | Management | 172.16.1.0/24 | - |
| 100 | Internal WLAN | 10.0.0.0/24 | Internal |
| 200 | Guest WLAN | 10.1.0.0/24 | Guest |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Open the controller**

```text
https://172.16.1.10
Username: admin
Password: Cisco123
```

<div dir="rtl">

افتح المتصفح من PC1 وادخل على العنوان ده. Cisco بتوصي بتغيير كلمة السر الافتراضية في أي شبكة حقيقية.

</div>

**Step 2 — Look around the GUI**

```text
MONITOR | WLANs | CONTROLLER | WIRELESS | SECURITY | MANAGEMENT | COMMANDS
```

<div dir="rtl">

- **MONITOR**: حالة الـ controller والـ APs والأجهزة المتصلة
- **WLANs**: الشبكات اللاسلكية نفسها
- **WIRELESS**: الـ Access Points وإعدادات الراديو
- **SECURITY**: المصادقة والتشفير

</div>

**Step 3 — Create the dynamic interfaces**

```text
Interface Name: Internal   VLAN ID: 100   IP: 10.0.0.10
Interface Name: Guest      VLAN ID: 200   IP: 10.1.0.10
```

<div dir="rtl">

الـ **dynamic interface** بتربط كل WLAN بـ VLAN على الشبكة السلكية. الـ management interface (172.16.1.10) بيفضل لإدارة الـ controller نفسه.

</div>

**Step 4 — Create the WLANs**

```text
WLANs → Create New → WLAN
Profile Name: Internal   SSID: Internal   Interface: Internal
Profile Name: Guest      SSID: Guest      Interface: Guest
```

**Step 5 — Add security**

```text
Internal: Layer 2 Security = WPA2 + AES, Auth Key Mgmt = PSK
Guest:    Layer 2 Security = WPA2 + AES (أو Web authentication)
```

**Step 6 — Enable and verify**

```text
Status: Enabled   (على الـ WLAN)
MONITOR → Clients
```

<div dir="rtl">

وصّل Laptop أو Smartphone بالـ SSID **Internal** وهيشوف عنوان من 10.0.0.0/24. الـ Guest هيشوف عنوان من 10.1.0.0/24. فصل تام بين الشبكتين.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| WLC | جهاز التحكم المركزي في الـ APs |
| AP | نقطة الوصول اللاسلكية |
| SSID | اسم الشبكة اللاسلكية |
| WLAN | الشبكة اللاسلكية المنطقية |
| Dynamic Interface | واجهة بتربط WLAN بـ VLAN |
| WPA2 / PSK | تشفير وكلمة سر مشتركة |

___
<br>

# Quick Review

## مراجعة سريعة

**What does a WLC do?**
بيدير كل الـ APs من مكان واحد.

**What links a WLAN to a VLAN?**
الـ dynamic interface.

**Why have separate Internal and Guest WLANs?**
عشان الضيوف ما يوصلوش لموارد الشركة.

**Which encryption should you use?**
WPA2 مع AES.

**How do you see connected clients?**
MONITOR ثم Clients.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تسيب كلمة سر الـ admin الافتراضية.**

**2. تربط الـ Guest بنفس VLAN الـ Internal.** الضيوف هيوصلوا لموارد الشركة.

**3. تنسى تفعّل الـ WLAN.** Status = Enabled.

**4. تستخدم شبكة مفتوحة من غير تشفير.**

**5. تنسى إن الـ APs لازم تتسجل على الـ WLC الأول.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One controller, many access points, one WLAN per audience.**
>
> **controller واحد، access points كتير، وشبكة لكل فئة.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

لو عندك 50 access point في شركة، مش هتقعد تفتح كل واحد وتظبطه. فيه جهاز مركزي اسمه WLC بيدير الـ 50 دول من شاشة واحدة.

انت بتدخل على الـ WLC من المتصفح، وتعمل شبكتين: Internal للموظفين، وGuest للضيوف. كل واحدة مربوطة بـ VLAN مختلف، عشان الضيف يشوف الإنترنت بس ومايشوفش سيرفرات الشركة.

الربط بين الشبكة اللاسلكية والسلكية بيتم بـ **dynamic interface**. بتقول "الـ WLAN دي تروح VLAN 100".

والأمان: WPA2 مع AES وكلمة سر قوية. ومتنساش تفعّل الـ WLAN، لأنها بتتعمل Disabled افتراضيًا.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
