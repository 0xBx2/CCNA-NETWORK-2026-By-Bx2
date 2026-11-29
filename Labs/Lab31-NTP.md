<img src="../Assets/Lab31-NTP-By-Bx2.png">

# Lab 31 — NTP: Network Time Synchronization

## لاب 31 — الـ NTP: توحيد الوقت في الشبكة

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الوقت في الشبكة مش رفاهية. لو كل جهاز بساعته، اللوجات مش هتترتب صح، والشهادات هتقع، وتتبع حادثة أمنية بيبقى مستحيل.

**NTP** بيخلي كل الأجهزة تاخد وقتها من مصدر واحد. الراوتر اللي بيثق فيه بيبقى **NTP Server**، والباقي **NTP Clients**.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
        R2 ──── R1 ──── R3
         │      │
         └──────┘
              │
           Internet
```

| Link | Network | R1 | R2 | R3 |
|---|---|---|---|---|
| R1—R2 | 192.168.12.0/30 | .1 | .2 | — |
| R1—R3 | 192.168.13.0/30 | .1 | — | .2 |
| R2—R3 | 192.168.23.0/30 | — | .1 | .2 |
| R1—Internet | 203.0.113.0/30 | .1 | — | — |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Set the software clock**

```cisco
R1(config)#clock set 12:00:00 Dec 30 2020
R2(config)#clock set 12:00:00 Dec 30 2020
R3(config)#clock set 12:00:00 Dec 30 2020
```

```cisco
R1#show clock
12:00:16.967 UTC Wed Dec 30 2020
```

<div dir="rtl">

الصيغة: `clock set HH:MM:SS MONTH DAY YEAR`. لاحظ إن كل راوتر بدأ من نفس اللحظة، وبعد ثواني بقى فيه فرق بينهم. ده بالظبط اللي الـ NTP بيحله.

</div>

**Step 2 — Set the timezone**

```cisco
R1(config)#clock timezone EST -5
R2(config)#clock timezone EST -5
R3(config)#clock timezone EST -5
```

**Step 3 — Make R1 the time source**

```cisco
R1(config)#ntp master 3
```

<div dir="rtl">

`ntp master` بيخلي الراوتر يعتمد على ساعته الداخلية ويبقى مصدر. الرقم **3** هو الـ **stratum**، يعني بعد كام خطوة من الساعة الذرية.

</div>

**Step 4 — Point the clients at R1**

```cisco
R2(config)#ntp server 192.168.12.1
R3(config)#ntp server 192.168.13.1
```

**Step 5 — Verify**

```cisco
R2#show ntp status
show ntp associations
show clock
```

```text
Clock is synchronized, stratum 4, reference is 192.168.12.1
```

<div dir="rtl">

لو ظهرت **Clock is unsynchronized**، يبقى لسه محتاج وقت. استنى دقيقة وجرب تاني.

</div>

**Step 6 — Authenticate the time source (optional but important)**

```cisco
R1(config)#ntp authentication-key 1 md5 Bx2Secret
R1(config)#ntp trusted-key 1
R1(config)#ntp authenticate

R2(config)#ntp authentication-key 1 md5 Bx2Secret
R2(config)#ntp trusted-key 1
R2(config)#ntp authenticate
R2(config)#ntp server 192.168.12.1 key 1
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| NTP | بروتوكول توحيد الوقت |
| Stratum | بعد الجهاز عن المصدر الأساسي |
| NTP Master | الجهاز اللي بيدي الوقت |
| NTP Client | الجهاز اللي بياخد الوقت |
| Authentication Key | مفتاح للتحقق من المصدر |

___
<br>

# Quick Review

## مراجعة سريعة

**Why does time matter in a network?**
اللوجات والشهادات وتتبع الأحداث كلهم بيعتمدوا عليه.

**What does `ntp master 3` do?**
بيخلي الراوتر مصدر وقت بـ stratum 3.

**Which command shows sync state?**
`show ntp status`.

**What does stratum 4 mean on a client?**
إنه على بعد 4 خطوات من المصدر الأساسي.

**Why use NTP authentication?**
عشان جهاز مزيف ما يقدرش يدي وقت غلط للشبكة.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى تحط timezone.** الوقت UTC واللوجات مش مفهومة.

**2. تفتكر إن NTP بيظبط الوقت فورًا.** محتاج وقت للتقارب.

**3. تسيب NTP مفتوح للكل.** استخدم authentication.

**4. تحط stratum أقل من المصدر.** لازم يكون أعلى.

**5. تنسى إن الساعة الداخلية بترجع بعد restart.** ظبطها أو اعتمد على NTP.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One clock, everybody follows.**
>
> **ساعة واحدة والكل يمشي عليها.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل شركة كل موظف فيها بساعته. اجتماع الساعة 10، واحد جه 9:45 وواحد جه 10:15، واللوجات مكتوبة بأوقات مختلفة، ولما تحصل مشكلة محدش عارف يترتب الأحداث.

الـ NTP بيحل ده: جهاز واحد بيبقى المصدر، والباقي بياخدوا منه. الراوتر الأساسي اسمه **master**، والباقي **clients**.

الـ **stratum** هو مقياس لمدى قرب الجهاز من الساعة الأصلية. المصدر stratum 1، اللي بياخد منه 2، وهكذا. كل ما الرقم يكبر كل ما الثقة تقل.

في اللاب، R1 بقى master بـ stratum 3، وR2 وR3 بياخدوا منه. وبعد شوية، `show ntp status` بيقولك synchronized.

ونقطة أمان: لو حد قدر يزور مصدر الوقت، يقدر يلخبط اللوجات كلها. عشان كده بنستخدم authentication key.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
