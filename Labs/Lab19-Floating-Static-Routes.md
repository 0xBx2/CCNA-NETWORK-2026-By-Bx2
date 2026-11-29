<img src="../Assets/Lab19-Floating-Static-Routes-By-Bx2.png">

# Lab 19 — Floating Static Routes and Failover Testing

## لاب 19 — المسارات الثابتة العائمة واختبار الفشل

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 40 – 50 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

عندك طريق رئيسي للإنترنت، وعايز طريق احتياطي يشتغل لوحده لو الأساسي وقع. الحل اسمه **Floating Static Route**: مسار ثابت بإدارة (**Administrative Distance**) أعلى من المسار الأساسي، فبيبقى موجود في الإعدادات لكنه مش بيدخل جدول التوجيه غير لما الأساسي يختفي.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
        ISPBR1 ── SPR1 ── R1 ── SW1 ── PC1 (10.0.1.1)
                       │  │
        ISPBR2 ── SPR2 ── R2 ── SW2 ── SRV1 (10.0.2.1)
```

| Device | Role |
|---|---|
| SPR1, SPR2 | روترات حدود الـ ISP |
| ISPBR1, ISPBR2 | روترات المزود |
| R1, R2 | راوترات المؤسسة |
| PC1 | 10.0.1.1 |
| SRV1 | 10.0.2.1 |

___
<br>

# Administrative Distance

## الإدارة الإدارية

| Route Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| **Static (modified)** | **أي رقم أكبر من 1** |
| OSPF | 110 |
| EIGRP | 90 |

<div dir="rtl">

القاعدة: **أقل رقم بيكسب**. عشان كده المسار الثابت العائم بياخد رقم زي 120، فبيبقى أقل أولوية من OSPF (110)، ومش بيظهر في الجدول غير لما OSPF يختفي.

</div>

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Baseline**

```cisco
R1# show ip route
R1# show ip ospf neighbor
```

<div dir="rtl">

في الأول الطريق الأساسي شغال بالـ OSPF، فالمسار الافتراضي شغال من OSPF.

</div>

**Step 2 — Add the floating route**

```cisco
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.14 120
```

<div dir="rtl">

الرقم **120** في الآخر هو الـ AD. من غيره المسار هيبقى AD 1 وبيبقى هو الأساسي.

</div>

**Step 3 — Check it is inactive**

```cisco
R1# show ip route
```

<div dir="rtl">

المسار العائم مش هيظهر في الجدول، لأنه أعلى AD من OSPF. لو ظهر، يبقى فيه مشكلة في الـ OSPF أصلًا.

</div>

**Step 4 — Break the primary link**

```cisco
R1(config)# interface g0/2/0
R1(config-if)# shutdown
```

```text
%OSPF-5-ADJCHG: Process 1, Nbr 203.0.113.14 on GigabitEthernet0/2/0 from FULL to DOWN
```

**Step 5 — Watch the failover**

```cisco
R1# show ip route
R1# traceroute 10.0.2.1
```

<div dir="rtl">

دلوقتي المسار العائم بيظهر بحرف **S**، والترافيك بيمشي من الطريق التاني. الفشل حصل في ثواني من غير أي تدخل منك.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Floating Static Route | مسار ثابت احتياطي بإدارة أعلى |
| Administrative Distance | ثقة البروتوكول، الأقل أفضل |
| Failover | التحول التلقائي للمسار الاحتياطي |
| Convergence | استقرار التوجيه بعد تغيير |
| OSPF Neighbor | جار OSPF، بيربط علاقة تبادل معلومات |

___
<br>

# Quick Review

## مراجعة سريعة

**What makes a static route "float"?**
رقم **AD** أعلى من المسار الأساسي.

**Why 120 and not 1?**
لأن 1 أقل من OSPF (110)، فالمسار هيبقى أساسي مش احتياطي.

**How do you test the failover?**
بتقفل المنفذ الأساسي وتشوف الجدول بيتغير.

**Will the floating route show in the table while the primary works?**
لا، بيبقى موجود في الإعدادات بس.

**What if both routes have the same AD?**
بيحصل **Load Balancing** على الاتنين، مش احتياطي.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى رقم الـ AD.** المسار بيبقى أساسي بدل احتياطي.

**2. تحط AD أقل من الأساسي.** بيقلب الأدوار.

**3. تختبر من غير ما تقفل الوصلة.** مش هتشوف الفشل بجد.

**4. تفتكر إن العائم بيشتغل لوحده من غير مسار أساسي.** لو مفيش أساسي، العائم بيبقى هو الأساسي على طول.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Same destination, higher distance, waiting in the shadows.**
>
> **نفس الوجهة، إدارة أعلى، مستني في الظل.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

تخيل عندك طريق رئيسي للشغل، وطريق تاني أطول شوية. إنت بتمشي الرئيسي كل يوم، والتاني بتعرفه بس مش بتستخدمه. أول ما الرئيسي يتقفل، تروح على التاني على طول.

ده بالظبط المسار الثابت العائم. بتكتبه في الإعدادات، لكن بتحط له رقم إدارة عالي، فالسويتش أو الراوتر بيقول: "ده موجود، بس مش هستخدمه غير لو الأساسي مشي".

والرقم ده مهم: أقل رقم بيكسب. OSPF رقمه 110، فلو كتبت مسار بـ 120، هيبقى أقل أولوية ومش هيظهر في الجدول. ولما تقفل الوصلة الأساسية، الـ OSPF بيختفي، والـ 120 بيطلع مكانه.

واختبار الفشل جزء أساسي من اللاب: لو ما قفلتش الوصلة، إنت مش متأكد إن الحاجة شغالة. الاختبار الحقيقي هو إنك تكسر الحاجة بإيدك وتشوف النظام بيتصرف إزاي.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
