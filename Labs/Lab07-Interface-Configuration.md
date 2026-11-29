<img src="../Assets/Lab07-Interface-Configuration-By-Bx2.png">

# Lab 07 — Interface Configuration & Device Management

## لاب 07 — إعداد المنافذ وإدارة الأجهزة

> **Level:** Beginner · **Tool:** Cisco Packet Tracer · **Time:** 35 – 45 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

اللاب ده مش عن بروتوكول جديد، هو عن الشغل اليومي على الأجهزة: تسمّي المنافذ، تحدد سرعتها، تكتب وصف لكل منفذ، وتقفل المنافذ اللي مش مستخدمة.

الأوامر دي شكلها صغيرة، لكنها اللي بتفرق بين شبكة بتتصلح في دقيقة وشبكة بتتصلح في ساعة.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
PC1 ─┐
PC2 ─┼── SW1 ── SW2 ── R1
PC3 ─┤
PC4 ─┘

LAN: 172.16.0.0/16
```

___
<br>

# Addressing Plan

## خطة العناوين

| Device | Interface | IP Address | Mask | Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 172.16.255.254 | 255.255.0.0 | — |
| PC1 | NIC | 172.16.0.1 | 255.255.0.0 | 172.16.255.254 |
| PC2 | NIC | 172.16.0.2 | 255.255.0.0 | 172.16.255.254 |
| PC3 | NIC | 172.16.0.3 | 255.255.0.0 | 172.16.255.254 |
| PC4 | NIC | 172.16.0.4 | 255.255.0.0 | 172.16.255.254 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Hostnames**

```cisco
hostname R1
```

```cisco
hostname SW1
```

```cisco
hostname SW2
```

**Step 2 — Router interface**

```cisco
interface g0/0
ip address 172.16.255.254 255.255.0.0
no shutdown
```

**Step 3 — PC addresses**

<div dir="rtl">

كل جهاز بياخد عنوان من نفس الشبكة، والـ **Gateway** هو عنوان منفذ الراوتر.

</div>

**Step 4 — Verify**

```cisco
show ip interface brief
```

**Step 5 — Speed and duplex**

```cisco
speed 1000
duplex full
```

<div dir="rtl">

السرعة والاتجاه مش دايمًا لازم تحددهم بإيدك، لأن الأجهزة الحديثة بتتفق عليهم تلقائيًا (**Auto-negotiation**). لكن لما تحددهم بإيدك على طرف واحد بس، ممكن يحصل عدم تطابق (**Duplex Mismatch**) ويسبب مشاكل أداء غريبة. القاعدة: يا تحدد على الطرفين، يا تسيب الاتنين تلقائي.

</div>

**Step 6 — Interface descriptions**

```cisco
description R1
description SW2
description PC1
```

<div dir="rtl">

الوصف مش بيأثر على الترافيك، لكنه بيظهر في `show interfaces status` وبيوفر عليك وقت كبير لما ترجع للجهاز بعد شهر.

</div>

**Step 7 — Disable unused interfaces**

```cisco
interface range g0/1 - 24
shutdown
```

<div dir="rtl">

أي منفذ مش مستخدم هو باب مفتوح. قفله أفضل من إنك تسيبه، وده جزء من تأمين الأجهزة الأساسي اللي بدأناه في اللاب الرابع.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Speed | سرعة المنفذ |
| Duplex | اتجاه الإرسال، كامل أو نصفي |
| Auto-negotiation | اتفاق تلقائي على السرعة والاتجاه |
| Duplex Mismatch | عدم تطابق بيسبب بطء وأخطاء |
| Description | وصف مكتوب للمنفذ |
| interface range | تطبيق أمر على مجموعة منافذ |

___
<br>

# Quick Review

## مراجعة سريعة

**Why add a description to an interface?**
عشان تعرف المنفذ رايح فين من غير ما تتبع الكابل بإيدك.

**What happens with a duplex mismatch?**
الشبكة بتشتغل لكن ببطء وأخطاء متكررة، وساعات تظهر **late collisions**.

**Should you hard-set speed on one side only?**
لا. يا الطرفين، يا سيبهم تلقائي.

**Why shut down unused ports?**
لأنها أبواب مفتوحة، وقفلها بيمنع أي جهاز غريب من الدخول.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحدد السرعة على طرف واحد.** أشهر سبب لمشكلة أداء مش مفهومة.

**2. تسيب المنافذ كلها مفتوحة.** مش خطر أمني بس، كمان بيلخبطك في قراءة الحالة.

**3. تنسى إن description بيظهر في أوامر معينة بس.** لو مش شايفه، جرب `show interfaces status`.

**4. تخلط بين shutdown على المنفذ و shutdown للجهاز.** الأول بيقفل منفذ، التاني بيطفي الجهاز.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **A labelled, limited port is a manageable port.**
>
> **منفذ موصوف ومقفول هو منفذ تحت السيطرة.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

في الأول كل حاجة شكلها شغالة: العناوين مظبوطة والكابلات متوصلة. طيب ليه بنعمل الحاجات الإضافية دي؟

أول حاجة: `description`. تخيل جهاز سويتش فيه 24 منفذ، وجاي بعد ست شهور تدور على المنفذ اللي رايح للراوتر. من غير وصف، هتقعد تتبع الكابلات. بوصف واحد، بتقرأ اسمه وخلاص.

تاني حاجة: السرعة والاتجاه. الأجهزة الحديثة بتتفق لوحدها، فمش لازم تتدخل. لكن لو حد حدد السرعة على طرف واحد بس، الطرف التاني مش هيفهم، وساعتها بيحصل Duplex Mismatch. المشكلة دي خبيثة: الشبكة شغالة، بس بطيئة، وفيها أخطاء غريبة. عشان كده القاعدة: يا الطرفين، يا سيبهم.

تالت حاجة: قفل المنافذ اللي مش مستخدمة. المنفذ الفاضي هو شباك مفتوح في الحيطة. أي حد يوصل كابل يدخل شبكتك. أمر `shutdown` على مجموعة منافذ بيقفلهم كلهم مرة واحدة.

الفكرة اللي تخرج بيها: الشبكة مش بس إنها تشتغل، الشبكة إنك تقدر تديرها. والوصف والقفل والسرعة كلهم أدوات إدارة، مش رفاهية.

</div>

___
<br>

<div dir="rtl">

**المصدر:** اللاب ده متبني على Day 09 من ريبو https://github.com/TushanDorsey/Network-Engineering-Labs-CCNA-2026 ، واتعادت صياغته وشرحه بالعربي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
