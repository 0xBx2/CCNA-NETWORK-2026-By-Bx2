<img src="../Assets/Lab22-OSPF-Reference-Bandwidth-By-Bx2.png">

# Lab 22 — OSPF: Reference Bandwidth, Hello Timers, and Default Route Injection

## لاب 22 — الـ OSPF: النطاق المرجعي ومؤقتات الترحيب وحقن المسار الافتراضي

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ OSPF بيحسب تكلفة كل طريق من سرعة الوصلة. المشكلة إن الحساب ده قديم: بيعتبر 100 ميجا هي السرعة القصوى، فأي وصلة أسرع منها بتاخد نفس التكلفة. يعني جيجابت و10 جيجابت عندهم نفس الرقم.

اللاب ده بيصلح المشكلة دي بالـ **Reference Bandwidth**، وبيظبط مؤقتات الترحيب، وبيكمل موضوع حقن المسار الافتراضي.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
     R1 ──── R2 ──── R4 ── SW1 ── PC1
      │               │
      └──── R3 ───────┘
     │
   ISPR1
```

| Router | Interfaces |
|---|---|
| R1 | G0/0 10.0.12.1/30، F1/0 10.0.13.1/30، G3/0 203.0.113.1/30، Lo0 1.1.1.1/32 |
| R2 | G0/0 10.0.12.2/30، F1/0 10.0.24.1/30، Lo0 2.2.2.2/32 |
| R3 | F1/0 10.0.13.2/30، F2/0 10.0.34.1/30، Lo0 3.3.3.3/32 |
| R4 | F1/0 10.0.24.2/30، F2/0 10.0.34.2/30، G0/0 192.168.4.254/24 |

___
<br>

# The Cost Problem

## مشكلة التكلفة

<div dir="rtl">

معادلة التكلفة: **Reference Bandwidth ÷ سرعة الوصلة**.

الافتراضي 100 ميجا. جيجابت = 1000 ميجا، فالتكلفة = 100 ÷ 1000 = 0.1، والـ OSPF بيقرّبها لـ **1**. و10 جيجابت برضه بتطلع 1. يعني كل الوصلات السريعة بقت متساوية، والـ OSPF مش قادر يفرق بينهم.

</div>

| Link | Speed | Cost (default 100) | Cost (reference 10000) |
|---|---|---|---|
| FastEthernet | 100 Mbps | 1 | 100 |
| GigabitEthernet | 1000 Mbps | 1 | 10 |
| 10 Gigabit | 10000 Mbps | 1 | 1 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Raise the reference bandwidth**

```cisco
router ospf 1
auto-cost reference-bandwidth 10000
```

<div dir="rtl">

الأمر ده لازم يتعمل على **كل** الراوترات بنفس الرقم. لو راوتر واحد مختلف، الحسابات هتختلف والمسارات هتتلخبط.

</div>

**Step 2 — Check the new costs**

```cisco
show ip ospf interface brief
```

**Step 3 — Hello and dead timers**

```cisco
interface g0/0
ip ospf hello-interval 5
ip ospf dead-interval 20
```

<div dir="rtl">

الافتراضي على الشبكات البثية: **hello 10** ثانية و **dead 40** ثانية. المؤقتات لازم تكون متطابقة على الطرفين، وإلا الجيران مش هيتكوّنوا.

قاعدة سريعة: الـ dead interval بيساوي 4 أضعاف الـ hello في الحالة العادية.

</div>

**Step 4 — Default route injection**

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
default-information originate
```

**Step 5 — Verify**

```cisco
show ip ospf neighbor
show ip ospf interface g0/0
show ip route
```

<div dir="rtl">

في `show ip ospf interface` هتلاقي الـ **Hello** و **Dead** و **Cost** كلهم في نفس الشاشة. لو الجيران مش ظاهرين، أول حاجة تشوفها هي المؤقتات.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Reference Bandwidth | النطاق المرجعي لحساب التكلفة |
| Cost | تكلفة الوصلة في OSPF |
| Hello Interval | كل قد إيه بيبعت ترحيب |
| Dead Interval | بعد قد إيه يعتبر الجار وقع |
| Adjacency | علاقة جيران كاملة |
| ASBR | راوتر بيحقن مسارات خارجية |

___
<br>

# Quick Review

## مراجعة سريعة

**Why does OSPF give Gigabit and 10 Gigabit the same cost by default?**
لأن النطاق المرجعي 100 ميجا، وأي سرعة أعلى بتطلع تكلفة أقل من 1 وبتتقرّب لـ 1.

**How do you fix it?**
بـ `auto-cost reference-bandwidth` برقم أعلى، على كل الراوترات.

**What are the default hello and dead timers?**
10 و40 ثانية على الشبكات البثية.

**What happens if timers differ between two routers?**
مش هيتكوّن جيران، وهتفضل الحالة **DOWN**.

**Does changing the reference bandwidth affect neighbors?**
مش بيقطع الجيران، لكنه بيغيّر التكاليف والمسارات.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تحط النطاق المرجعي على راوتر واحد.** كل راوتر بيحسب لوحده، فلازم الرقم يكون واحد في الشبكة.

**2. تنسى إن التكلفة بتتقرّب.** أقل من 1 بتبقى 1.

**3. تغير المؤقتات على طرف واحد.** الجيران بيقعوا فورًا.

**4. تفتكر إن تغيير المؤقتات بيسرّع التقارب دايمًا.** بيقلل وقت اكتشاف الفشل، لكنه بيزود الحمل كمان.

**5. تنسى إن default-information originate محتاج مسار فعلي.** الأمر لوحده مش بيعمل حاجة.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **Old math, fast links: set the reference first.**
>
> **حسابات قديمة ووصلات سريعة: ظبط النطاق المرجعي الأول.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ OSPF بيقيس جودة الطريق بحاجة اسمها التكلفة، والتكلفة دي بتتحسب من سرعة الوصلة. بس الحساب قديم: بيعتبر إن أسرع حاجة في الدنيا 100 ميجا.

النتيجة؟ وصلة جيجابت ووصلة 10 جيجابت عندهم نفس التكلفة، الاتنين 1. يعني الراوتر مش قادر يفرق بينهم، وممكن يختار طريق أبطأ وهو فاكر إنه زي الأسرع.

الحل إنك ترفع النطاق المرجعي، مثلاً 10000. ساعتها الجيجابت بتبقى 10، والـ 10 جيجابت بتبقى 1، والفرق بقى واضح. بس خد بالك: الرقم ده لازم يكون واحد على كل الراوترات، وإلا كل واحد هيحسب بطريقة مختلفة والمسارات هتتلخبط.

الجزء التاني: المؤقتات. الراوتر بيبعت رسالة ترحيب كل 10 ثواني، ولو مسمعش من جاره 40 ثانية بيعتبره وقع. المؤقتين دول لازم يكونوا نفس الرقم على الطرفين، وإلا الجيران مش هيتعرفوا أصلًا.

والجزء الأخير هو نفس فكرة اللاب اللي فات: الراوتر اللي على الحدود بيحقن مسار افتراضي في الـ OSPF، عشان كل الراوترات تعرف فين مخرج الإنترنت.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
