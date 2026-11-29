<img src="../Assets/Lab27-IPv6-Static-Routes-By-Bx2.png">

# Lab 27 — IPv6 Static Routes, SLAAC, and Backup Paths

## لاب 27 — مسارات IPv6 الثابتة والـ SLAAC والمسار الاحتياطي

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 50 – 60 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الشبكة هنا مبنية على IPv6 بالكامل، والأجهزة بتاخد عنوانها لوحدها من الراوتر عن طريق **SLAAC**. والراوترات بتتوصل بمسارات **ثابتة**، مع مسار احتياطي بيمشي على وصلات serial.

هتلاقي وصلات الـ serial ملهاش عنوان global خالص، شغالة بـ link-local بس. وده مقصود: بيخليك تستخدم الـ link-local كـ next-hop.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 ── R1 ══ S0/0/0 ══ R2 ══ S0/0/1 ══ R3 ── PC2
            │                              │
            └──── G0/1 2001:DB8:0:13::/64 ──┘
```

| Device | Interface | IPv6 | Prefix |
|---|---|---|---|
| R1 | G0/0 | 2001:DB8:0:1::1 | /64 (شبكة PC1) |
| R1 | G0/1 | 2001:DB8:0:13::1 | /64 (الوصلة المباشرة لـ R3) |
| R1 | S0/0/0 | link-local فقط | serial لـ R2 |
| R2 | S0/0/0 / S0/0/1 | link-local فقط | الراوتر الاحتياطي |
| R3 | G0/1 | 2001:DB8:0:13::2 | /64 |
| R3 | G0/0 | 2001:DB8:0:3::1 | /64 (شبكة PC2) |
| PC1 | Fa0 | 2001:DB8:0:1::2 | عبر SLAAC |
| PC2 | Fa0 | 2001:DB8:0:3::2 | عبر SLAAC |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Enable IPv6 routing everywhere**

```cisco
R1(config)#ipv6 unicast-routing
R2(config)#ipv6 unicast-routing
R3(config)#ipv6 unicast-routing
```

<div dir="rtl">

الأمر ده بيعمل حاجتين: بيمرر باقات IPv6، وبعته للـ **Router Advertisement** هو اللي بيخلي الأجهزة تعمل SLAAC لوحدها.

</div>

**Step 2 — Let the PCs build their own address**

```text
PC1>ipconfig
IPv6 Address: 2001:DB8:0:1::2
Prefix Length: /64
Default Gateway: 2001:DB8:0:1::1
```

```text
PC2>ipconfig
IPv6 Address: 2001:DB8:0:3::2
Prefix Length: /64
Default Gateway: 2001:DB8:0:3::1
```

**Step 3 — Primary static routes over the direct link**

```cisco
R1(config)#ipv6 route 2001:DB8:0:3::/64 2001:DB8:0:13::2
R3(config)#ipv6 route 2001:DB8:0:1::/64 2001:DB8:0:13::1
```

**Step 4 — Backup path through R2**

```cisco
! على R1: مسار احتياطي بمسافة إدارية أعلى
R1(config)#ipv6 route 2001:DB8:0:3::/64 s0/0/0 FE80::2 FE80::2 200
```

<div dir="rtl">

الفكرة نفسها في IPv4: المسار الأساسي بمسافة 1، والاحتياطي بمسافة أعلى (200 هنا) فمش بيظهر في الجدول غير لما الأساسي يقع.

</div>

**Step 5 — Verify**

```cisco
R1#show ipv6 route
show ipv6 route static
```

```text
S    2001:DB8:0:3::/64 [1/0] via 2001:DB8:0:13::2
```

```text
PC1>ping 2001:DB8:0:3::2
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Step 6 — Break the primary and watch the backup**

```cisco
R1(config)#interface g0/1
R1(config-if)#shutdown
```

<div dir="rtl">

بعد ما الوصلة الأساسية تقع، المسار الاحتياطي بيظهر في الجدول. رجّع الواجهة بـ `no shutdown` وهترجع للأساسي.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| SLAAC | الجهاز يبني عنوانه من إعلان الراوتر |
| Router Advertisement | إعلان الراوتر بالشبكة والبوابة |
| Floating Static | مسار احتياطي بمسافة أعلى |
| Next-Hop | الخطوة التالية |
| Administrative Distance | ثقة المسار |

___
<br>

# Quick Review

## مراجعة سريعة

**How does a PC get an IPv6 address without a DHCP server?**
بـ SLAAC من إعلانات الراوتر.

**Which command makes the router send those advertisements?**
`ipv6 unicast-routing`.

**Why is the backup route's AD set higher?**
عشان يفضل مخفي لحد ما الأساسي يقع.

**What next-hop do you use on a link with link-local only?**
الـ link-local بتاع الجار.

**How do you see only static IPv6 routes?**
`show ipv6 route static`.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `ipv6 unicast-routing`.** الأجهزة مش هتاخد عنوان.

**2. تحط المسار الاحتياطي بنفس المسافة الإدارية.** الاتنين هيظهروا وممكن يحصل تعارض.

**3. تكتب next-hop link-local من غير واجهة خارجة.** بعض الأجهزة بترفض.

**4. تفتكر إن SLAAC محتاج سيرفر.** مش محتاج، الراوتر لوحده كفاية.

**5. تنسى إن /64 شرط أساسي لـ SLAAC.**

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Hosts build themselves, routers point at each other.**
>
> **الأجهزة بتبني نفسها، والراوترات بتشاور على بعض.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

في IPv4 كنت بتقعد تحط عناوين للأجهزة بإيدك أو تعمل DHCP. في IPv6 فيه حاجة أحلى اسمها SLAAC: الراوتر بينادي على الشبكة ويقول "الشبكة دي 2001:DB8:0:1::/64 وأنا البوابة"، والجهاز بيسمع وبيبني عنوانه لوحده.

عشان ده يحصل لازم `ipv6 unicast-routing` يكون مفعّل، لأنه هو اللي بيخلي الراوتر يبعت الإعلانات دي.

بعد كده الراوترات محتاجة تعرف الطرق لبعض. هنا بنستخدم مسارات ثابتة. الأساسي بيمشي على الوصلة المباشرة، والاحتياطي بيمشي على وصلات الـ serial عن طريق R2.

نقطة مهمة: الوصلة الاحتياطية بمسافة إدارية أعلى، يعني لو الأساسي شغال مش هتظهر في الجدول أصلاً. وده اللي عايزينه: تفضل مخفية لحد ما تحتاجها.

والاختبار: تعمل shutdown على الواجهة الأساسية، تشوف المسار الاحتياطي ظهر، والـ ping لسه شغال.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
