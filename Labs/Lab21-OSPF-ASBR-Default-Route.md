<img src="../Assets/Lab21-OSPF-ASBR-Default-Route-By-Bx2.png">

# Lab 21 — OSPF: ASBR Default Route Injection and Passive Interfaces

## لاب 21 — الـ OSPF: حقن المسار الافتراضي وتصميم الواجهات الخاملة

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الشبكة الداخلية شغالة بالـ **OSPF**، وعندها مخرج واحد للإنترنت. إزاي كل الراوترات تعرف إن أي حاجة مش معروفة تروح للمخرج ده؟

الحل: الراوتر اللي على الحدود بيحقن مسار افتراضي في الـ OSPF، وده اللي اسمه **ASBR**، يعني راوتر حدود بين نظامين.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
        ISPR1
          │ 203.0.113.0/30
         R1 ──── R2 ──── R4 ── SW1 ── PC1
          │               │        192.168.4.0/24
          └──── R3 ───────┘
```

| Router | Key interfaces |
|---|---|
| R1 | G3/0 203.0.113.1/30، G0/0 10.0.12.1/30، F1/0 10.0.13.1/30، Lo0 1.1.1.1/32 |
| R2 | G0/0 10.0.12.2/30، F1/0 10.0.24.1/30، Lo0 2.2.2.2/32 |
| R3 | F1/0 10.0.13.2/30، F2/0 10.0.34.1/30، Lo0 3.3.3.3/32 |
| R4 | F1/0 10.0.24.2/30، F2/0 10.0.34.2/30، G0/0 192.168.4.254/24 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Interfaces**

<div dir="rtl">

كل راوتر بياخد عناوينه، والـ loopback بيتعمل لكل واحد عشان يكون فيه **Router ID** ثابت.

</div>

**Step 2 — Start OSPF**

```cisco
router ospf 1
router-id 1.1.1.1
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
passive-interface loopback0
```

<div dir="rtl">

الـ **wildcard mask** هنا هي عكس الـ subnet mask. شبكة /30 قناعها 255.255.255.252، فالـ wildcard بيبقى 0.0.0.3.

</div>

**Step 3 — Inject the default route**

```cisco
! On R1
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
default-information originate
```

<div dir="rtl">

الراوتر لازم يكون عنده مسار افتراضي فعلي الأول، وبعدها أمر `default-information originate` بينشره في الـ OSPF لباقي الراوترات.

</div>

**Step 4 — Passive interfaces**

```cisco
router ospf 1
passive-interface g0/0
```

<div dir="rtl">

الواجهة اللي رايحة لجهاز مستخدم مش محتاجة رسائل OSPF. لو خليتها شغالة، أي جهاز ممكن يبعت رسائل OSPF وتدخل في حسابات مش صح.

</div>

**Step 5 — Verify**

```cisco
show ip ospf neighbor
show ip route
show ip ospf interface brief
```

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| OSPF | بروتوكول توجيه حالة الوصلة |
| ASBR | راوتر حدود بيحقن مسارات خارجية |
| default-information originate | نشر المسار الافتراضي في OSPF |
| Passive Interface | واجهة بدون رسائل OSPF |
| Wildcard Mask | عكس قناع الشبكة |
| Router ID | رقم بيعرّف الراوتر في OSPF |
| Area 0 | المنطقة الرئيسية |

___
<br>

# Quick Review

## مراجعة سريعة

**What is an ASBR?**
راوتر على حدود النظام، بيحقن مسارات من بره في الـ OSPF.

**What is needed before default-information originate?**
مسار افتراضي موجود فعلًا على الراوتر.

**Why use passive-interface on user ports?**
عشان تمنع رسائل OSPF على واجهات مش محتاجاها.

**What is a wildcard mask for 255.255.255.252?**
0.0.0.3.

**What does the O in show ip route mean?**
مسار اتعلمه الراوتر من **OSPF**.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى المسار الافتراضي على الراوتر.** الأمر مش هينشر حاجة.

**2. تخلط بين wildcard والـ subnet mask.** لو عكستهم، الشبكة مش هتعلن صح.

**3. تسيب كل الواجهات شغالة.** رسائل زيادة ومخاطر أمنية.

**4. تنسى router-id.** الراوتر بيختار واحد لوحده، وممكن ما يعجبكش.

**5. تفتكر إن default-information originate بيشتغل على الراوترات التانية.** هو أمر بيتعمل على الراوتر اللي عنده المخرج بس.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One exit, announced to everyone.**
>
> **مخرج واحد، ومعروف للكل.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الشبكة الداخلية كلها بتتكلم OSPF، وكل راوتر عارف الشبكات اللي جواه. لكن فيه حاجة واحدة محدش عارفها: الإنترنت. لأن الإنترنت مش شبكة بتعلن نفسها في OSPF.

فالراوتر اللي على الحدود، اللي هو R1، بيقول للباقي: "أنا عندي المخرج، وأي حاجة مش عارفينها ابعتوها ليا". الأمر اللي بيعمل ده اسمه `default-information originate`.

بس خد بالك: الأمر ده مش بيعمل المسار، هو بينشره. لازم يكون عندك مسار افتراضي فعلي الأول.

وفيه جزء تاني في اللاب مهم في الشغل الحقيقي: `passive-interface`. الواجهة اللي رايحة لجهاز مستخدم مش محتاجة OSPF خالص. لو سبتها شغالة، أي حد يوصل جهاز ممكن يبعت رسائل ويخرب حسابات الـ OSPF.

والـ wildcard mask حاجة بتلخبط الناس: هو عكس القناع. /30 قناعها 255.255.255.252، فالـ wildcard بيبقى 0.0.0.3.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
