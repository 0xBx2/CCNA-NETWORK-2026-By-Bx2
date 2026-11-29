<img src="../Assets/Lab39-Dynamic-NAT-By-Bx2.png">

# Lab 39 — Dynamic NAT and PAT

## لاب 39 — الترجمة الديناميكية والـ PAT

> **Level:** Intermediate · **Tool:** Cisco Packet Tracer · **Time:** 45 – 55 دقيقة

___
<br>

# What This Lab Is About

## اللاب ده عن إيه

<div dir="rtl">

الـ Static NAT بيحتاج عنوان عام لكل جهاز. لو عندك 50 جهاز، يبقى 50 عنوان عام. ده مكلف.

**Dynamic NAT** بياخد من **pool** جاهز ويوزع مؤقت. و**PAT** بيروح أبعد: كل الأجهزة بتشارك عنوان واحد، والفرق بينهم في **رقم البورت**.

</div>

___
<br>

# The Topology

## التوبولوجي

```text
   PC1 PC2 PC3 ── R1 ── 203.0.113.0/30 ── Internet Router ── Server (8.8.8.8)
              172.16.0.0/24
```

| Device | IP |
|---|---|
| PC1 | 172.16.0.1/24 |
| PC2 | 172.16.0.2/24 |
| PC3 | 172.16.0.3/24 |
| R1 G0/1 | 172.16.0.254/24 |
| R1 G0/0 | 203.0.113.1/30 |
| NAT Pool | 100.0.0.1 – 100.0.0.2 |

___
<br>

# Step By Step

## خطوات التنفيذ

**Step 1 — Inside and outside**

```cisco
R1(config)#interface g0/1
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface g0/0
R1(config-if)#ip nat outside
```

**Step 2 — Who gets translated**

```cisco
R1(config)#access-list 1 permit 172.16.0.0 0.0.0.255
```

**Step 3 — The pool**

```cisco
R1(config)#ip nat pool POOL1 100.0.0.1 100.0.0.2 netmask 255.255.255.0
```

**Step 4 — Tie them together**

```cisco
R1(config)#ip nat inside source list 1 pool POOL1
```

<div dir="rtl">

أول جهاز بياخد 100.0.0.1، والتاني 100.0.0.2. التالت؟ مش هيلاقي عنوان فاضل. ده الفرق الجوهري عن PAT.

</div>

**Step 5 — Test**

```text
PC1>ping 8.8.8.8
PC2>ping 8.8.8.8
PC3>ping 8.8.8.8
```

```text
PC3: Destination host unreachable.
```

**Step 6 — Switch to PAT**

```cisco
R1(config)#no ip nat inside source list 1 pool POOL1
R1(config)#ip nat inside source list 1 interface g0/0 overload
```

<div dir="rtl">

كلمة **overload** هي اللي بتحول dynamic NAT لـ PAT. دلوقتي كل الأجهزة بتشارك عنوان الواجهة الخارجية، والبورت هو اللي بيفرقهم.

</div>

**Step 7 — Verify**

```cisco
R1#show ip nat translations
```

```text
Pro Inside global      Inside local     Outside local   Outside global
icmp 203.0.113.1:1024  172.16.0.1:1024  8.8.8.8:1024    8.8.8.8:1024
icmp 203.0.113.1:1025  172.16.0.2:1025  8.8.8.8:1025    8.8.8.8:1025
```

<div dir="rtl">

لاحظ: نفس العنوان الخارجي **203.0.113.1**، بس بورتات مختلفة **1024** و **1025**. ده الـ PAT.

</div>

___
<br>

# Key Terms

## أهم المصطلحات

| English | Meaning |
|---|---|
| Dynamic NAT | ترجمة من pool مؤقت |
| PAT | كل الأجهزة على عنوان واحد ببورتات |
| Pool | مجموعة عناوين جاهزة |
| overload | تفعيل الـ PAT |
| Inside Local | العنوان الخاص |

___
<br>

# Quick Review

## مراجعة سريعة

**What is the difference between dynamic NAT and PAT?**
Dynamic بيوزع من pool، PAT بيستخدم عنوان واحد ببورتات.

**What does overload do?**
بيحول dynamic NAT لـ PAT.

**Why did the third PC fail with dynamic NAT?**
لأن الـ pool فيه عنوانين بس.

**Which command shows the translations?**
`show ip nat translations`.

**How does PAT tell sessions apart?**
برقم البورت.

___
<br>

# Common Mistakes

## أخطاء شائعة

<div dir="rtl">

**1. تنسى `overload`.** الـ pool بيمتلي وتلاقي الأجهزة التالية مش شغالة.

**2. تحط ACL مش مطابق للشبكة الداخلية.**

**3. تنسى inside أو outside.**

**4. تفتكر إن PAT بيشتغل على أي عنوان.** لازم interface واحد مميز.

**5. تنسى clear translations بعد تعديل.** `clear ip nat translation *`.

</div>

___
<br>

# Key Idea

## الفكرة الأساسية

> **One public address, many inside devices, ports tell them apart.**
>
> **عنوان عام واحد وأجهزة كتير جوه، والبورت هو اللي بيفرقهم.**

___
<br>

# شرح مُبسط اكتر بالعاميه

<div dir="rtl">

الـ static NAT زي ما تكون بتدي كل موظف رقم تليفون خارجي خاص بيه. لو عندك 50 موظف، يبقى 50 رقم. ده غالي.

الـ dynamic NAT بيدي كل موظف رقم من مجموعة جاهزة، بس الرقم بيرجع بعد ما يخلص. المشكلة لو المجموعة فيها رقمين بس وعندك 3 موظفين، التالت مش هيلاقي.

الـ PAT أذكى: كل الموظفين بيشاركوا رقم واحد، والفرق بينهم في رقم الغرفة (البورت). الراوتر بيفتكر إن المكالمة دي رقم 1024 لأحمد، و1025 لمحمد.

عشان كده كل البيوت بتستخدم PAT، مش static NAT.

</div>

<br><br>
<h1 align="center">BY Bx2 ❤️.</h1>
